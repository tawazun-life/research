# HL7 Parsing & Building Engine — Technical Design

**Version:** 1.0  
**Author:** Integration Architecture Team  
**Status:** Draft for Review  
**Target Stack:** .NET 8 (C#), NHapi 3.x, MongoDB (collection-based), Reflection-driven mapper

---

## 1. Executive Summary

This document describes the design and implementation of a **metadata-driven HL7 engine** that can parse and build HL7 v2.x messages of *any* version (v2.3, v2.3.1, v2.4, v2.5, v2.5.1, v2.6, v2.7, v2.8) for *any* message type (`ADT_A04`, `ORM_O01`, `ORU_R01`, `DFT_P03`, `VXU_V04`, `SIU_S12`, `MDM_T02`, etc.) per *any* laboratory / trading partner.

The engine is built on top of **NHapi** (the .NET port of HAPI) and uses **JSON mapping descriptors** (derived from XML such as the attached `ORM_R01 v231` mapping) that wire CureMD domain attributes to NHapi object paths. At runtime, the engine resolves these paths via **C# reflection**, eliminating the need to hand-code parser/builder classes for every message variant.

**Key benefits**

- **Zero-code onboarding** of a new lab / message type — just publish JSON mapping + segment metadata.
- **Bidirectional**: the same mapping JSON drives both *inbound* parsing (HL7 → C#) and *outbound* building (C# → HL7).
- **Per-laboratory customization** via `LaboratoryId` foreign key on every metadata document.
- **Strategy pattern** for component-specific behavior (`LabOrder`, `LabResult`, `RadiologyOrder`, `Immunization`, `ADT`, `Charges`, etc.).
- **Strongly typed** data model still available — the engine populates POCOs the rest of the system already uses.

---

## 2. Glossary

| Term | Meaning |
|------|---------|
| **HL7 v2.x** | Pipe-delimited healthcare messaging standard (e.g., `MSH\|^~\&\|...`). |
| **NHapi** | .NET port of HAPI; provides version-specific message structures (`NHapi.Model.V231.Message.ORM_O01`, etc.). |
| **MLLP** | Minimum Lower Layer Protocol; TCP framing for HL7 (`<VT>msg<FS><CR>`). |
| **CureMD attribute** | Property path on the internal C# domain model (e.g., `PID.PatientName.first`). |
| **NHapi attribute** | Reflection path inside the NHapi message tree (e.g., `PATIENT.PID.GetPatientName(?).GivenName.Value`). |
| **Mapping JSON** | Per `(LaboratoryId, MessageType, Version)` document describing field-by-field translation between CureMD and NHapi. |
| **Strategy** | Implementation of `IHL7DataFillStrategy` that knows how to map *one* logical component (e.g., `LabOrderStrategy`). |
| **Direction** | `Inbound` = lab → CureMD (parse), `Outbound` = CureMD → lab (build). |

---

## 3. Goals & Non-Goals

### 3.1 Goals

1. Parse and build HL7 v2.x messages of any version supported by NHapi.
2. Drive everything from metadata (`HL7Messages`, `HL7Segments`, `Laboratory`) — no per-message C# classes.
3. Support *per-laboratory* mapping overrides without code changes.
4. Provide a single public API surface: `IHL7Engine.Parse(...)` and `IHL7Engine.Build(...)`.
5. Be testable: every mapping must be validatable in isolation.
6. Honor MLLP framing characters and HL7 encoding/separators per laboratory.
7. Emit appropriate ACK/NACK on inbound flows (when wired to a transport).

### 3.2 Non-Goals (Phase 1)

- HL7 v3 / CDA / FHIR (separate engines, possibly bridged later).
- A visual mapping designer UI (CLI/JSON only in v1).
- Full conformance profile validation (basic structural validation only).
- Transport layer (MLLP listener / SFTP / HTTPS) — the engine consumes/produces HL7 *strings*; transport is a separate concern.

---

## 4. High-Level Architecture

```
                        ┌────────────────────────────────────────────┐
                        │              HL7 Engine (Library)          │
                        │                                            │
   HL7 string ────►──┐  │  ┌──────────────┐    ┌──────────────────┐ │
   (Inbound)         │  │  │ Engine API   │    │ Metadata Loader  │ │
                     ├──┼─►│ Parse/Build  │◄───┤ (Mongo / Cache)  │◄┼──── HL7Messages
   C# DTO ──────────►│  │  └──────┬───────┘    └──────────────────┘ │     HL7Segments
   (Outbound)           │         │                                  │     Laboratory
                        │         ▼                                  │
                        │  ┌──────────────────────┐                  │
                        │  │ Strategy Resolver    │                  │
                        │  │ (LabOrder, Result..) │                  │
                        │  └──────┬───────────────┘                  │
                        │         │                                  │
                        │         ▼                                  │
                        │  ┌──────────────────────┐  ┌────────────┐  │
                        │  │ Reflection Mapper    │◄─┤ NHapi      │  │
                        │  │ (path resolver +     │  │ Pipe/XML   │  │
                        │  │  setter/getter)      │  │ Parser     │  │
                        │  └──────────────────────┘  └────────────┘  │
                        │                                            │
                        └────────────────────────────────────────────┘
```

The engine sits **between** the transport layer (MLLP listener, SFTP poller, REST endpoint) and the domain layer (CureMD POCOs / database). It does *not* perform I/O on its own.

---

## 5. Data Model (Persistence)

The three collections below are MongoDB-style document collections (the design is equally valid for SQL with `JSONB` columns).

### 5.1 `Laboratory`

Trading-partner identity and capability flags.

| Field | Type | Notes |
|-------|------|-------|
| `_id` | ObjectId | Primary key (referenced as `LaboratoryId` everywhere). |
| `Name` | string | Lab name. |
| `Description` | string | |
| `Address1` | string | |
| `Address2` | string | |
| `City` | string | |
| `State` | string | |
| `Zip` | string | |
| `SupportInbound` | bool | Whether this lab sends us messages. |
| `SupportOutbound` | bool | Whether we send messages to this lab. |
| `Active` | bool | Soft enable flag. |
| `AddedBy` / `AddedDate` | string / DateTime | Audit. |
| `UpdatedBy` / `UpdatedDate` | string / DateTime | Audit. |

### 5.2 `HL7Messages`

One document per `(LaboratoryId, MessageType, Direction)` combination.

| Field | Type | Notes |
|-------|------|-------|
| `_id` (`MessageId`) | ObjectId | Primary key. |
| `FieldSeparator` | char | Default `\|`. |
| `ComponentSeparator` | char | Default `^`. |
| `RepetitionSeparator` | char | Default `~`. |
| `SubComponentSeparator` | char | Default `&`. |
| `EscapeChar` | char | Default `\`. |
| `FileStart` | string | MLLP `<VT>` (`0x0B`) or empty for batch files. |
| `FileEnd` | string | MLLP `<FS><CR>` (`0x1C 0x0D`). |
| `MessageSeparator` | string | Newline between messages in batch. |
| `MessageType` | string | `ORM_O01`, `ORU_R01`, `ADT_A04`, `DFT_P03`, `VXU_V04`, etc. |
| `Version` | string | `v23`, `v231`, `v25`, `v251`, `v26`, `v27`, `v28`. |
| `NHapiMappingJson` | string (BSON) | The mapping document (converted from your XML). |
| `HL7DataFillStrategyName` | string | FQN of strategy, e.g., `Engine.Strategies.LabOrderStrategy`. |
| `TypeSegmentName` | string | Discriminator segment, typically `MSH`. |
| `TypeSegmentValue` | string | Discriminator value, e.g., `ORM^O01`. |
| `ContentSegmentName` | string | E.g., `OBR` for orders. |
| `ContentSegmentValue` | string | Optional sub-discriminator. |
| `ContentSegmentType` | string | Free text label. |
| `SegmentTypeName` | string | E.g., `ORC`. |
| `SegmentTypeValue` | string | E.g., `NW`, `CA`. |
| `ComponentType` | enum | `LabOrder` \| `LabResult` \| `RadiologyOrder` \| `Immunization` \| `ADT` \| `Charge` \| `Document`. |
| `MessageDirection` | enum | `Inbound` \| `Outbound`. |
| `RequireCCD` | bool | If a CCD attachment must accompany the message. |
| `LaboratoryId` | ObjectId | FK to `Laboratory`. |
| `AddedBy/Date`, `UpdatedBy/Date` | audit | |

### 5.3 `HL7Segments`

Per-field validation/coding metadata. Many rows per `MessageId`.

| Field | Type | Notes |
|-------|------|-------|
| `_id` | ObjectId | |
| `MessageId` | ObjectId | FK to `HL7Messages`. |
| `LaboratoryId` | ObjectId | FK to `Laboratory` (denormalized for fast scoped queries). |
| `SegmentName` | string | `MSH`, `PID`, `PV1`, `OBR`, `OBX`, `NTE`, etc. |
| `FieldId` | int | 1-based HL7 field index. |
| `SubFieldId` | int | 1-based component index (`0` if N/A). |
| `SubComponentId` | int | 1-based subcomponent index (`0` if N/A). |
| `RecordType` | enum | `Field` \| `SubField` \| `SubComponent`. |
| `FieldName` | string | Logical name (e.g., `PatientName.first`). |
| `DataType` | string | HL7 datatype: `ST`, `CX`, `XPN`, `XAD`, `TS`, `CE`, etc. |
| `DataLength` | int | Max length per spec. |
| `IsRequired` | bool | |
| `ValidData` | string (JSON) | Optional value-set list / regex. |
| `FieldEncoding` | string | Encoding hints (`UTF-8`, `Latin-1`). |
| `UsePartnerCoding` | bool | If true, run partner-specific code-system translation. |
| `IsRepeat` | bool | Repeating field. |
| `IsActive` | bool | |
| `AddedBy/Date`, `UpdatedBy/Date` | audit | |

### 5.4 Indexes

```
Laboratory        : { Active: 1, Name: 1 }
HL7Messages       : { LaboratoryId: 1, MessageType: 1, MessageDirection: 1 }  (UNIQUE)
HL7Messages       : { ComponentType: 1 }
HL7Segments       : { MessageId: 1, SegmentName: 1, FieldId: 1, SubFieldId: 1 }  (UNIQUE)
HL7Segments       : { LaboratoryId: 1, IsActive: 1 }
```

---

## 6. Mapping JSON Schema

The XML you provided is converted into JSON of the following shape. (All path strings are preserved verbatim — including the `?` placeholder for repetition indices and the `?ORC`, `?OBR`, `?OBX`, `?DG1`, `?NTE` group discriminators that NHapi uses to navigate `ORDER`/`ORDER_DETAIL`/`OBSERVATION` groups.)

```jsonc
{
  "MessageType": "ORM_R01",
  "Version": "v231",
  "Segments": {
    "MSH": {
      "Fields": [
        { "CureMDAttrPath": "MSH.EncodingCharacters",
          "NHapiAttrPath":  "MSH.EncodingCharacters.Value" },
        { "CureMDAttrPath": "MSH.SendingApplication",
          "NHapiAttrPath":  "MSH.SendingApplication.NamespaceID.Value" },
        {
          "Type": "MessageType",
          "SubFields": [
            { "CureMDAttrPath": "MSH.MessageType.MessageType",
              "NHapiAttrPath":  "MSH.MessageType.MessageType.Value" },
            { "CureMDAttrPath": "MSH.MessageType.TriggerEvent",
              "NHapiAttrPath":  "MSH.MessageType.TriggerEvent.Value" }
          ]
        }
        /* ... */
      ]
    },
    "PID":  { "Fields": [ /* ... */ ] },
    "PD1":  { "Fields": [ /* ... */ ] },
    "PV1":  { "Fields": [ /* ... */ ] },
    "IN1":  { "Fields": [ /* ... */ ], "Repeats": true },
    "GT1":  { "Fields": [ /* ... */ ] },
    "ORC":  { "Fields": [ /* ... */ ], "Group": "ORDER" },
    "OBR":  { "Fields": [ /* ... */ ], "Group": "ORDER.ORDER_DETAIL" },
    "DG1":  { "Fields": [ /* ... */ ], "Group": "ORDER.ORDER_DETAIL", "Repeats": true },
    "OBX":  { "Fields": [ /* ... */ ], "Group": "ORDER.ORDER_DETAIL.OBSERVATION", "Repeats": true },
    "NTE":  { "Fields": [ /* ... */ ], "Group": "ORDER.ORDER_DETAIL", "Repeats": true }
  }
}
```

### 6.1 Path Conventions

| Token in path | Meaning |
|--------------|---------|
| `PATIENT`, `ORDER`, `ORDER_DETAIL`, `OBSERVATION` | NHapi *group* navigation. The mapper treats these as direct property accesses on the message structure. |
| `GetXxx(?)` | NHapi *repeating* accessor; `?` is replaced at runtime with the iteration index (0-based). |
| `Get<Segment>(?XYZ)` | Repeating *segment* group; the suffix (`?ORC`, `?OBR`, `?OBX`, `?DG1`, `?NTE`) tells the engine which logical group iterator to drive. |
| `.SetLongDate(param)` / `.SetShortDate(param)` | Method-call sentinel for date setters. The mapper recognizes the `.SetXxx(param)` suffix and invokes the method with the converted value instead of assigning to a property. |
| `.Value` | Final NHapi `Primitive.Value` (string). |
| `.Data` | Used for `OBX.GetObservationValue(?).Data` — the wrapped `Varies.Data` object. |

### 6.2 Special Encoding Mapping (`MSH-1` / `MSH-2`)

The mapping treats `MSH.EncodingCharacters` as a plain string write, but the **engine pre-sets** `MSH-1` (Field Separator) and `MSH-2` (Encoding Characters) on the message before invoking field mapping, because NHapi requires these to exist for the `PipeParser` to encode anything else.

---

## 7. Engine Components

### 7.1 Public API

```csharp
namespace CureMD.HL7.Engine;

public interface IHL7Engine
{
    // INBOUND: HL7 string -> populated C# domain object
    ParseResult<TDomain> Parse<TDomain>(
        string laboratoryId,
        string messageType,             // e.g. "ORM_O01"
        string hl7Message,
        CancellationToken ct = default) where TDomain : class, new();

    // OUTBOUND: C# domain object -> HL7 string (pipe-delimited)
    BuildResult Build<TDomain>(
        string laboratoryId,
        string messageType,
        TDomain domain,
        CancellationToken ct = default) where TDomain : class;
}

public sealed class ParseResult<T>
{
    public bool       Success    { get; init; }
    public T?         Data       { get; init; }
    public string?    Ack        { get; init; }   // generated MSA-bearing ACK
    public IReadOnlyList<EngineDiagnostic> Diagnostics { get; init; } = [];
}

public sealed class BuildResult
{
    public bool       Success    { get; init; }
    public string?    Hl7Message { get; init; }   // framed (with FileStart/FileEnd if configured)
    public IReadOnlyList<EngineDiagnostic> Diagnostics { get; init; } = [];
}

public sealed record EngineDiagnostic(
    DiagnosticSeverity Severity,
    string SegmentPath,
    string Code,
    string Message);
```

### 7.2 Component Catalog

| Component | Responsibility |
|----------|----------------|
| `IHL7Engine` / `HL7Engine` | Façade. Orchestrates load → strategy → mapper → NHapi. |
| `IMetadataRepository` | Loads `Laboratory`, `HL7Messages`, `HL7Segments` from Mongo. |
| `IMetadataCache` | In-memory `MemoryCache` with sliding TTL (default 5 min). Avoids Mongo hits on hot paths. |
| `IMessageFactory` | Resolves NHapi `IMessage` for `(MessageType, Version)` via the `NHapi.Model.V<x>.Message` namespaces. Uses reflection + a static type cache. |
| `IHL7DataFillStrategy` | Per-component strategy: `LabOrderStrategy`, `LabResultStrategy`, `RadiologyOrderStrategy`, `ImmunizationStrategy`, `AdtStrategy`, `ChargeStrategy`, `DocumentStrategy`. |
| `IStrategyResolver` | Returns the strategy by `HL7DataFillStrategyName` (FQN) using DI keyed services. |
| `INHapiPathResolver` | The reflection engine. Walks dotted paths, handles `Get*(?)`, `SetXxx(param)`, indexers, and primitive `.Value` writes. |
| `ISeparatorPolicy` | Applies per-lab separators (`|`, `^`, `~`, `&`, `\`) before parsing/encoding. |
| `IAckBuilder` | Produces ACK/NACK (AA/AE/AR) given an inbound message + outcome. |
| `IDiagnosticsSink` | Collects warnings/errors during a run; surfaced in `*.Diagnostics`. |
| `IValidationService` | Optional. Validates required fields, lengths, and `ValidData` from `HL7Segments`. |
| `IPartnerCodingService` | Optional. Translates code systems where `UsePartnerCoding == true`. |

---

## 8. Reflection Path Resolver — The Heart of the Engine

Every value travels through `INHapiPathResolver`. It must handle four shapes seen in the mapping XML:

| Shape | Example | Action |
|-------|---------|--------|
| **Plain property write** | `MSH.SendingFacility.NamespaceID.Value` | Walk properties, set leaf string. |
| **Repeating accessor** | `PATIENT.PID.GetPatientName(?).GivenName.Value` | Replace `?` with current index, invoke `GetPatientName(int)`. |
| **Group discriminator** | `GetORDER(?ORC).ORC.OrderControl.Value` | `?ORC` is mapped to the *ORC iteration counter* maintained by the strategy. |
| **Method setter sentinel** | `MSH.DateTimeOfMessage.TimeOfAnEvent.SetLongDate(param)` | Walk to `TimeOfAnEvent`, then invoke `SetLongDate(DateTime)` instead of assigning to `.Value`. |

### 8.1 Pseudocode

```csharp
public object? ResolveForRead(IMessage root, string path, IndexContext ctx) =>
    Walk(root, Tokenize(path), ctx, write: false, value: null);

public void ResolveForWrite(IMessage root, string path, object? value, IndexContext ctx) =>
    Walk(root, Tokenize(path), ctx, write: true, value: value);

private static IReadOnlyList<PathToken> Tokenize(string path)
{
    // Split on '.', then classify each token:
    //  - "GetX(?TAG)"     -> RepeatingGetter("X", tag:"TAG")
    //  - "GetX(?)"        -> RepeatingGetter("X", tag:null)   // local index
    //  - "SetX(param)"    -> MethodSetter("X")                // terminal
    //  - "Value" / "Data" -> Leaf
    //  - otherwise        -> Property
}

private object? Walk(object current, IReadOnlyList<PathToken> tokens,
                     IndexContext ctx, bool write, object? value)
{
    for (int i = 0; i < tokens.Count; i++)
    {
        var t = tokens[i];
        bool isLast = (i == tokens.Count - 1);

        switch (t.Kind)
        {
            case PathTokenKind.Property:
                current = current.GetType().GetProperty(t.Name)!.GetValue(current)!;
                break;

            case PathTokenKind.RepeatingGetter:
                int idx = ctx.IndexFor(t.Tag);              // group-aware index
                var mi  = current.GetType().GetMethod("Get" + t.Name, [typeof(int)])!;
                current = mi.Invoke(current, new object[]{ idx })!;
                break;

            case PathTokenKind.MethodSetter:
                if (!write) throw new InvalidOperationException("Setter on read");
                var setter = current.GetType()
                                    .GetMethods()
                                    .First(m => m.Name == "Set" + t.Name && m.GetParameters().Length == 1);
                setter.Invoke(current, new[]{ ConvertForSetter(value, setter) });
                return null;

            case PathTokenKind.Leaf:
                if (write)
                {
                    var pi = current.GetType().GetProperty(t.Name)!;
                    pi.SetValue(current, ConvertForLeaf(value, pi.PropertyType));
                    return null;
                }
                return current.GetType().GetProperty(t.Name)!.GetValue(current);
        }
    }
    return current;
}
```

### 8.2 Caching

`PropertyInfo` and `MethodInfo` lookups are memoized per `(Type, Name, ParamSig)` in a `ConcurrentDictionary`. A cold call is ~10–40 µs; warm calls are ~150–300 ns — fast enough for high-volume inbound feeds.

### 8.3 `IndexContext`

Repeating groups (`ORDER`, `OBSERVATION`) and repeating segments (`OBX`, `NTE`, `DG1`, `IN1`) need *coordinated* counters. The strategy creates an `IndexContext` per logical iteration and pins values:

```csharp
ctx.Set("ORC", 0);
ctx.Set("OBR", 0);
foreach (var order in orders) {
    ctx.Set("OBX", 0);
    foreach (var obs in order.Observations) {
        // mapper drives all OBX-tagged paths with current OBX index
        Map(obs);
        ctx.Increment("OBX");
    }
    ctx.Increment("ORC");
    ctx.Increment("OBR");
}
```

---

## 9. Strategy Pattern

Each `ComponentType` (`LabOrder`, `LabResult`, `RadiologyOrder`, `Immunization`, `ADT`, `Charge`, `Document`) has a strategy that knows the **shape** of its domain object and how to drive the iteration.

```csharp
public interface IHL7DataFillStrategy
{
    // INBOUND
    object Parse(IMessage nhapi, MappingDocument mapping, INHapiPathResolver resolver, Type domainType);

    // OUTBOUND
    void   Fill (IMessage nhapi, MappingDocument mapping, INHapiPathResolver resolver, object domain);
}
```

Example: `LabOrderStrategy` knows that an `ORM_O01` has *N* orders, each with *M* observations, and drives the `IndexContext` accordingly. The reflection mapper stays component-agnostic.

DI registration:

```csharp
services.AddKeyedSingleton<IHL7DataFillStrategy, LabOrderStrategy>("Engine.Strategies.LabOrderStrategy");
services.AddKeyedSingleton<IHL7DataFillStrategy, LabResultStrategy>("Engine.Strategies.LabResultStrategy");
// etc.
```

The `IStrategyResolver` looks up the strategy by FQN stored in `HL7Messages.HL7DataFillStrategyName`.

---

## 10. End-to-End Workflows

### 10.1 Inbound Workflow (Lab → CureMD)

```
1. Transport receives MLLP frame, strips <VT>...<FS><CR>.
2. Engine.Parse(labId, messageType, hl7) called.
3. Metadata Loader fetches HL7Messages + HL7Segments + Laboratory (cached).
4. Validate Direction == Inbound; else return diagnostic.
5. Apply per-lab separators via ISeparatorPolicy.
6. NHapi PipeParser.Parse(hl7) -> IMessage (typed by version).
7. Strategy.Parse(message, mapping, resolver, typeof(TDomain)) is invoked.
   - Walks mapping.Segments[*].Fields
   - For each field/sub-field: read value from NHapi via resolver (read mode),
     write to TDomain via reflection.
   - Drives IndexContext for repeating groups (ORDER, OBSERVATION, etc.).
8. Validation pass against HL7Segments rules (length, required, regex, value-set).
9. AckBuilder produces an AA/AE/AR ACK string.
10. Return ParseResult<TDomain> { Success, Data, Ack, Diagnostics }.
```

### 10.2 Outbound Workflow (CureMD → Lab)

```
1. Domain code calls Engine.Build(labId, messageType, dto).
2. Metadata loader fetches HL7Messages, HL7Segments, Laboratory.
3. Validate Direction == Outbound.
4. MessageFactory creates IMessage instance for (MessageType, Version)
   via reflection on NHapi.Model.V<ver>.Message.<MessageType>.
5. Engine pre-fills MSH-1 / MSH-2 (separators per lab).
6. Strategy.Fill(message, mapping, resolver, dto):
   - Walks dto via reflection using CureMDAttrPath as the property path.
   - For each value found: writes into NHapi via resolver (write mode).
7. Validation pass (length, required, value-set) against HL7Segments rules.
8. PipeParser.Encode(message) -> string.
9. Wrap with FileStart / FileEnd (MLLP framing) per HL7Messages config.
10. Return BuildResult { Success, Hl7Message, Diagnostics }.
```

---

## 11. Sequence Diagrams

### 11.1 Inbound (Mermaid)

```mermaid
sequenceDiagram
    autonumber
    participant T  as Transport (MLLP)
    participant E  as IHL7Engine
    participant MR as MetadataRepository
    participant MC as MetadataCache
    participant SR as StrategyResolver
    participant PR as PathResolver
    participant NH as NHapi PipeParser
    participant ST as Strategy
    participant V  as Validator
    participant A  as AckBuilder

    T  ->> E : Parse(labId, "ORU_R01", hl7)
    E  ->> MC: Get(labId,"ORU_R01","Inbound")
    alt cache miss
        MC ->> MR: Load
        MR -->> MC: HL7Messages + Segments + Laboratory
    end
    MC -->> E : MetadataBundle
    E  ->> NH: Parse(hl7)
    NH -->> E : IMessage (e.g. ORU_R01)
    E  ->> SR: Resolve("LabResultStrategy")
    SR -->> E : strategy
    E  ->> ST: Parse(message, mapping, resolver, typeof(LabResultDto))
    loop for each segment / field / repetition
        ST ->> PR: ResolveForRead(message, path, ctx)
        PR -->> ST: value
        ST ->> ST: write to LabResultDto via reflection
    end
    ST -->> E : LabResultDto
    E  ->> V : Validate(dto, segmentsMeta)
    V  -->> E : diagnostics
    E  ->> A : BuildAck(message, outcome)
    A  -->> E : ackString
    E  -->> T : ParseResult { Data=dto, Ack=ackString, Diagnostics }
```

### 11.2 Outbound (Mermaid)

```mermaid
sequenceDiagram
    autonumber
    participant D  as Domain Caller
    participant E  as IHL7Engine
    participant MR as MetadataRepository
    participant MF as MessageFactory
    participant SR as StrategyResolver
    participant ST as Strategy
    participant PR as PathResolver
    participant NH as NHapi PipeParser
    participant V  as Validator

    D  ->> E : Build(labId, "ORM_O01", labOrderDto)
    E  ->> MR: GetMetadata(labId,"ORM_O01","Outbound")
    MR -->> E : MetadataBundle
    E  ->> MF: Create("ORM_O01","v231")
    MF -->> E : IMessage
    E  ->> E : Pre-fill MSH-1 / MSH-2 (separators)
    E  ->> SR: Resolve("LabOrderStrategy")
    SR -->> E : strategy
    E  ->> ST: Fill(message, mapping, resolver, labOrderDto)
    loop each ORDER / each OBR / each OBX
        ST ->> PR: ResolveForWrite(message, path, value, ctx)
    end
    E  ->> V : Validate(message, segmentsMeta)
    V  -->> E : diagnostics
    E  ->> NH: Encode(message)
    NH -->> E : hl7String
    E  ->> E : Wrap FileStart/FileEnd (MLLP)
    E  -->> D : BuildResult { Hl7Message, Diagnostics }
```

### 11.3 Component Interaction (Mermaid)

```mermaid
flowchart LR
    subgraph Engine[HL7 Engine]
        API[IHL7Engine]
        MetaCache[MetadataCache]
        Repo[MetadataRepository]
        Factory[MessageFactory]
        Resolver[NHapiPathResolver]
        StratRes[StrategyResolver]
        Strat1[LabOrderStrategy]
        Strat2[LabResultStrategy]
        Strat3[ADTStrategy]
        Validator[Validator]
        AckB[AckBuilder]
    end

    NHapi[(NHapi V2.x Models)]
    Mongo[(MongoDB)]
    Domain[Domain DTOs]

    API --> MetaCache --> Repo --> Mongo
    API --> Factory --> NHapi
    API --> StratRes --> Strat1 & Strat2 & Strat3
    Strat1 & Strat2 & Strat3 --> Resolver --> NHapi
    Strat1 & Strat2 & Strat3 --> Domain
    API --> Validator
    API --> AckB
```

---

## 12. Implementation Guide

### 12.1 Project Layout

```
src/
  CureMD.HL7.Engine/                    (class library, .NET 8)
    Abstractions/
      IHL7Engine.cs
      IHL7DataFillStrategy.cs
      INHapiPathResolver.cs
      IMetadataRepository.cs
      IMetadataCache.cs
      IMessageFactory.cs
      IStrategyResolver.cs
      ISeparatorPolicy.cs
      IAckBuilder.cs
      IValidationService.cs
      IPartnerCodingService.cs
    Engine/
      HL7Engine.cs
      MetadataBundle.cs
      EngineDiagnostic.cs
      ParseResult.cs
      BuildResult.cs
    Mapping/
      MappingDocument.cs
      SegmentMap.cs
      FieldMap.cs
      PathToken.cs
      PathTokenizer.cs
      NHapiPathResolver.cs
      IndexContext.cs
      ReflectionCache.cs
    Metadata/
      MongoMetadataRepository.cs
      InMemoryMetadataCache.cs
      MessageFactory.cs
    Strategies/
      StrategyResolver.cs
      LabOrderStrategy.cs
      LabResultStrategy.cs
      RadiologyOrderStrategy.cs
      ImmunizationStrategy.cs
      AdtStrategy.cs
      ChargeStrategy.cs
      DocumentStrategy.cs
    Acks/
      AckBuilder.cs
    Validation/
      RuleValidator.cs
    DependencyInjection/
      ServiceCollectionExtensions.cs

  CureMD.HL7.Engine.Tools/              (CLI: import XML mappings → JSON; dry-run parser)
  CureMD.HL7.Engine.Tests/              (xUnit + sample HL7 fixtures)
```

### 12.2 NuGet Packages

```
NHapi.Base                            // core
NHapi.Model.V23                       // any versions you support
NHapi.Model.V231
NHapi.Model.V25
NHapi.Model.V251
NHapi.Model.V26
NHapi.Model.V27
NHapi.Model.V28
MongoDB.Driver
Microsoft.Extensions.Caching.Memory
Microsoft.Extensions.DependencyInjection.Abstractions
Microsoft.Extensions.Logging.Abstractions
Microsoft.Extensions.Options
System.Text.Json
```

### 12.3 DI Wiring

```csharp
public static IServiceCollection AddCureMDHL7Engine(
    this IServiceCollection services,
    Action<EngineOptions> configure)
{
    services.Configure(configure);
    services.AddSingleton<IMetadataRepository, MongoMetadataRepository>();
    services.AddSingleton<IMetadataCache, InMemoryMetadataCache>();
    services.AddSingleton<IMessageFactory, MessageFactory>();
    services.AddSingleton<INHapiPathResolver, NHapiPathResolver>();
    services.AddSingleton<ISeparatorPolicy, SeparatorPolicy>();
    services.AddSingleton<IAckBuilder, AckBuilder>();
    services.AddSingleton<IValidationService, RuleValidator>();
    services.AddSingleton<IStrategyResolver, StrategyResolver>();

    services.AddKeyedSingleton<IHL7DataFillStrategy, LabOrderStrategy>(
        "Engine.Strategies.LabOrderStrategy");
    services.AddKeyedSingleton<IHL7DataFillStrategy, LabResultStrategy>(
        "Engine.Strategies.LabResultStrategy");
    services.AddKeyedSingleton<IHL7DataFillStrategy, RadiologyOrderStrategy>(
        "Engine.Strategies.RadiologyOrderStrategy");
    services.AddKeyedSingleton<IHL7DataFillStrategy, ImmunizationStrategy>(
        "Engine.Strategies.ImmunizationStrategy");
    services.AddKeyedSingleton<IHL7DataFillStrategy, AdtStrategy>(
        "Engine.Strategies.AdtStrategy");
    services.AddKeyedSingleton<IHL7DataFillStrategy, ChargeStrategy>(
        "Engine.Strategies.ChargeStrategy");
    services.AddKeyedSingleton<IHL7DataFillStrategy, DocumentStrategy>(
        "Engine.Strategies.DocumentStrategy");

    services.AddSingleton<IHL7Engine, HL7Engine>();
    return services;
}
```

### 12.4 Engine Façade

```csharp
public sealed class HL7Engine : IHL7Engine
{
    private readonly IMetadataCache       _cache;
    private readonly IMessageFactory      _factory;
    private readonly INHapiPathResolver   _resolver;
    private readonly IStrategyResolver    _strategies;
    private readonly ISeparatorPolicy     _separators;
    private readonly IAckBuilder          _ackBuilder;
    private readonly IValidationService   _validator;
    private readonly ILogger<HL7Engine>   _log;

    // ctor omitted

    public ParseResult<TDomain> Parse<TDomain>(
        string laboratoryId, string messageType, string hl7,
        CancellationToken ct = default) where TDomain : class, new()
    {
        var meta = _cache.Get(laboratoryId, messageType, MessageDirection.Inbound)
                ?? throw new EngineException("Metadata not found");

        _separators.Apply(meta);

        var parser = new PipeParser();
        var msg    = parser.Parse(hl7);

        var strategy = _strategies.Resolve(meta.Header.HL7DataFillStrategyName);
        var domain   = (TDomain)strategy.Parse(msg, meta.Mapping, _resolver, typeof(TDomain));

        var diagnostics = _validator.Validate(msg, meta.Segments);
        var ack         = _ackBuilder.Build(msg, diagnostics);

        return new ParseResult<TDomain>
        {
            Success     = diagnostics.All(d => d.Severity != DiagnosticSeverity.Error),
            Data        = domain,
            Ack         = ack,
            Diagnostics = diagnostics
        };
    }

    public BuildResult Build<TDomain>(
        string laboratoryId, string messageType, TDomain dto,
        CancellationToken ct = default) where TDomain : class
    {
        var meta = _cache.Get(laboratoryId, messageType, MessageDirection.Outbound)
                ?? throw new EngineException("Metadata not found");

        var msg = _factory.Create(meta.Header.MessageType, meta.Header.Version);
        _separators.PreFillEncoding(msg, meta);

        var strategy = _strategies.Resolve(meta.Header.HL7DataFillStrategyName);
        strategy.Fill(msg, meta.Mapping, _resolver, dto);

        var diagnostics = _validator.Validate(msg, meta.Segments);

        var encoded = new PipeParser().Encode(msg);
        var framed  = $"{meta.Header.FileStart}{encoded}{meta.Header.FileEnd}";

        return new BuildResult
        {
            Success     = diagnostics.All(d => d.Severity != DiagnosticSeverity.Error),
            Hl7Message  = framed,
            Diagnostics = diagnostics
        };
    }
}
```

### 12.5 Message Factory (Reflection over NHapi versioned namespaces)

```csharp
public sealed class MessageFactory : IMessageFactory
{
    // version -> message-type -> Type
    private static readonly ConcurrentDictionary<(string Ver,string Msg), Type> _types = new();

    public IMessage Create(string messageType, string version)
    {
        var t = _types.GetOrAdd((version, messageType), key =>
        {
            // Examples:
            //   v231 + ORM_O01  -> NHapi.Model.V231.Message.ORM_O01
            //   v25  + ORU_R01  -> NHapi.Model.V25.Message.ORU_R01
            var nsVer = NormalizeVersion(key.Ver);          // "V231","V25",...
            var fqn   = $"NHapi.Model.{nsVer}.Message.{key.Msg}";
            var asm   = Assembly.Load($"NHapi.Model.{nsVer}");
            return asm.GetType(fqn, throwOnError: true)!;
        });

        return (IMessage)Activator.CreateInstance(t)!;
    }

    private static string NormalizeVersion(string v) => v.ToUpperInvariant() switch
    {
        "V23" or "V2.3"     => "V23",
        "V231" or "V2.3.1"  => "V231",
        "V24" or "V2.4"     => "V24",
        "V25" or "V2.5"     => "V25",
        "V251" or "V2.5.1"  => "V251",
        "V26" or "V2.6"     => "V26",
        "V27" or "V2.7"     => "V27",
        "V28" or "V2.8"     => "V28",
        _ => throw new NotSupportedException($"HL7 version '{v}' not supported")
    };
}
```

### 12.6 Sample Strategy: `LabOrderStrategy` (outbound build for `ORM_O01`)

```csharp
public sealed class LabOrderStrategy : IHL7DataFillStrategy
{
    public void Fill(IMessage nhapi, MappingDocument mapping,
                     INHapiPathResolver resolver, object domain)
    {
        var dto = (LabOrderDto)domain;
        var ctx = new IndexContext();

        // MSH (no iteration)
        FillSegment(nhapi, mapping["MSH"], resolver, dto.Header, ctx);

        // PID, PV1, GT1, IN1
        FillSegment(nhapi, mapping["PID"],  resolver, dto.Patient,  ctx);
        FillSegment(nhapi, mapping["PV1"],  resolver, dto.Visit,    ctx);
        FillSegment(nhapi, mapping["GT1"],  resolver, dto.Guarantor,ctx);

        for (int i = 0; i < dto.Insurances.Count; i++)
        {
            ctx.Set("IN1", i);
            FillSegment(nhapi, mapping["IN1"], resolver, dto.Insurances[i], ctx);
        }

        // Orders -> ORC + OBR + DG1* + OBX* + NTE*
        for (int o = 0; o < dto.Orders.Count; o++)
        {
            ctx.Set("ORC", o);
            ctx.Set("OBR", o);
            FillSegment(nhapi, mapping["ORC"], resolver, dto.Orders[o].Order,  ctx);
            FillSegment(nhapi, mapping["OBR"], resolver, dto.Orders[o].Filler, ctx);

            for (int d = 0; d < dto.Orders[o].Diagnoses.Count; d++)
            {
                ctx.Set("DG1", d);
                FillSegment(nhapi, mapping["DG1"], resolver, dto.Orders[o].Diagnoses[d], ctx);
            }
            for (int x = 0; x < dto.Orders[o].Observations.Count; x++)
            {
                ctx.Set("OBX", x);
                FillSegment(nhapi, mapping["OBX"], resolver, dto.Orders[o].Observations[x], ctx);
            }
            for (int n = 0; n < dto.Orders[o].Notes.Count; n++)
            {
                ctx.Set("NTE", n);
                FillSegment(nhapi, mapping["NTE"], resolver, dto.Orders[o].Notes[n], ctx);
            }
        }
    }

    public object Parse(IMessage nhapi, MappingDocument mapping,
                        INHapiPathResolver resolver, Type domainType)
    {
        // Mirror of Fill but reading instead of writing.
        // Iteration counts come from NHapi's reps (msg.PATIENT_RESULT.Count, etc.)
        // and are exposed via mapping metadata where the group name is known.
        throw new NotImplementedException(/* shown in code review */);
    }

    private static void FillSegment(IMessage msg, SegmentMap seg,
        INHapiPathResolver resolver, object source, IndexContext ctx)
    {
        foreach (var f in seg.Fields)
        {
            if (f.SubFields is { Count: > 0 })
            {
                foreach (var sub in f.SubFields)
                {
                    var v = ReflectionCache.GetValue(source, sub.CureMDAttrPath);
                    if (v is null) continue;
                    resolver.ResolveForWrite(msg, sub.NHapiAttrPath, v, ctx);
                }
            }
            else
            {
                var v = ReflectionCache.GetValue(source, f.CureMDAttrPath);
                if (v is null) continue;
                resolver.ResolveForWrite(msg, f.NHapiAttrPath, v, ctx);
            }
        }
    }
}
```

### 12.7 Mapping Loader (XML → JSON Tool)

A one-time CLI converts your existing XML files (like the `ORM_R01 v231` you provided) into the JSON shape from §6 and inserts them into `HL7Messages.NHapiMappingJson`. Run once per lab/message/version.

```bash
hl7engine import-mapping \
  --xml ./mappings/ORM_R01_v231.xml \
  --laboratory-id 64fa01d2... \
  --message-type ORM_O01 \
  --version v231 \
  --strategy Engine.Strategies.LabOrderStrategy \
  --component LabOrder \
  --direction Outbound
```

### 12.8 Validation Rules from `HL7Segments`

For every segment field, after parse/build the engine runs:

1. **Required** check (`IsRequired == true` and value is null/empty → `Error`).
2. **Length** check (`DataLength > 0` and value length exceeds → `Warning`).
3. **ValidData** check (if provided as JSON list/regex → `Error` on miss).
4. **Encoding** check (UTF-8 vs Latin-1 round-trip).
5. **PartnerCoding** translation (if `UsePartnerCoding`).

Diagnostics flow back in `ParseResult.Diagnostics` / `BuildResult.Diagnostics` and influence the ACK code (`AA` clean / `AE` app error / `AR` reject).

### 12.9 ACK Generation

```csharp
public string Build(IMessage inbound, IReadOnlyList<EngineDiagnostic> diags)
{
    var msh = (ISegment)inbound.GetStructure("MSH");
    var ack = new NHapi.Model.V25.Message.ACK();   // pick by inbound version
    DeepCopy.MshHeader(source: msh, dest: ack.MSH, swapSenderReceiver: true);

    var msa = ack.MSA;
    var hasError = diags.Any(d => d.Severity == DiagnosticSeverity.Error);
    msa.AcknowledgmentCode.Value = hasError ? "AE" : "AA";
    msa.MessageControlID.Value   = ((IPrimitive)msh.GetField(10, 0)).Value;

    if (hasError)
    {
        var err = ack.ERR;
        err.GetErrorCodeAndLocation(0).CodeIdentifyingError.Identifier.Value =
            diags.First(d => d.Severity == DiagnosticSeverity.Error).Code;
    }

    return new PipeParser().Encode(ack);
}
```

### 12.10 Threading & Concurrency

- The engine itself is **stateless** and **thread-safe** beyond the metadata cache.
- `PipeParser` is *not* expensive to instantiate — keep one per call to avoid hidden state.
- `IndexContext` is per-call, never shared.
- `ReflectionCache` uses `ConcurrentDictionary` for safe concurrent access.

### 12.11 Performance Targets

| Workload | Target |
|----------|--------|
| Inbound `ORU_R01` (single OBR, 10 OBX) | ≤ 5 ms p50, ≤ 15 ms p95 |
| Outbound `ORM_O01` (single OBR, 5 OBX) | ≤ 4 ms p50, ≤ 12 ms p95 |
| Cold mapping load (Mongo) | ≤ 50 ms |
| Cached mapping load | ≤ 5 µs |
| Sustained throughput per node | ≥ 2 000 msg/sec (mixed) |

### 12.12 Logging & Observability

- Structured logs via `Microsoft.Extensions.Logging`.
- One `EngineActivity` (`System.Diagnostics.ActivitySource`) per Parse/Build with tags: `lab.id`, `hl7.type`, `hl7.version`, `direction`, `outcome`, `diagnostic.count`.
- Counters: `hl7_messages_parsed_total`, `hl7_messages_built_total`, `hl7_validation_errors_total{lab,type}`.

### 12.13 Security

- Treat HL7 as PHI: encrypt at rest, scrub from logs except `MessageControlID`.
- Reject messages exceeding configurable size (default 5 MB).
- Defend against malformed escapes (`\F\`, `\S\`, `\R\`, `\T\`, `\E\`) by allowing NHapi to handle them; never `string.Replace` on HL7 raw text yourself.

### 12.14 Extensibility

- **New lab**: insert `Laboratory`, `HL7Messages`, `HL7Segments` rows; no deploy.
- **New message type**: as above + (only if needed) implement a new `IHL7DataFillStrategy`.
- **New HL7 version**: add `NHapi.Model.V<x>` reference + extend `MessageFactory.NormalizeVersion`.
- **Custom transformations**: implement `IPartnerCodingService` or a `IFieldTransformer` plugin invoked by the resolver.
- **Z-segments**: register custom segment type with NHapi's `IModelClassFactory`; mapping uses their property names normally.

---

## 13. Testing Strategy

### 13.1 Test Pyramid

| Layer | Coverage |
|-------|----------|
| Unit | Path tokenizer, reflection cache, separator policy, ack builder. |
| Mapping | Each `(lab, msg, ver)` mapping JSON: round-trip a golden HL7 file → DTO → HL7 and assert byte-equality (modulo whitespace). |
| Strategy | Each strategy with synthetic DTOs; assert the resulting HL7 segment counts and key fields. |
| Integration | Spin up Mongo (Testcontainers) + sample mappings; exercise `IHL7Engine` end-to-end. |
| Soak | 100 k mixed messages/min for 30 min; watch GC, latency p99, no memory growth. |

### 13.2 Golden Files

Keep `tests/Fixtures/<lab>/<msg>_<ver>/inbound.hl7` and `expected_dto.json` (and the reverse for outbound). Any change to mapping XML must update goldens or the build fails.

### 13.3 Mutation Tests on Mapping

A small CI job randomly drops one field from a golden HL7 and asserts validation flags it as `Error` when `IsRequired` is `true` for that field.

---

## 14. Migration / Rollout Plan

1. **Phase 0** — Ship engine with `ORM_O01 v2.3.1` (the mapping you already have) for one pilot lab, outbound only.
2. **Phase 1** — Add `ORU_R01 v2.3.1` inbound, with ACKs.
3. **Phase 2** — Onboard 3 more labs by inserting metadata only.
4. **Phase 3** — Add `ADT_A04`, `DFT_P03`, `VXU_V04`, `SIU_S12`.
5. **Phase 4** — Add v2.5.1 / v2.7 support; same engine, new metadata.
6. **Phase 5** — Decommission legacy hand-coded parsers.

---

## 15. Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| Mapping path drift across NHapi versions (e.g., `FamilyLastName` vs `FamilyName`). | Per-version mapping JSON; CI test with NHapi version pinning per `HL7Messages.Version`. |
| Reflection performance under load. | Cached `MethodInfo`/`PropertyInfo`; consider `System.Reflection.Emit` or compiled lambdas for hot paths if profiling shows need. |
| Z-segments cause `EncodingNotSupportedException`. | Register `ICustomSegmentParser` with NHapi up front. |
| Date format mismatch between labs (TS, DT, DTM). | Strategy-level `DateConverter` with per-lab configuration; the `SetShortDate`/`SetLongDate` sentinels in mapping pick precision. |
| Silent over-truncation when `DataLength` exceeded. | Validator emits `Warning`; configurable to escalate to `Error` per lab. |
| Mapping JSON drift vs `HL7Segments` rules. | Build-time validator that ensures every mapped path has a matching `HL7Segments` row. |

---

## 16. Open Questions

1. Should `ParseResult` carry the **raw NHapi message** for downstream consumers that want to inspect Z-segments not in the mapping?
2. Do we need a **graceful degradation** mode that returns partial DTOs when validation fails, or always all-or-nothing?
3. How are mapping JSONs **versioned** in Mongo — do we keep history per `(lab, msg, ver)` to allow replay of historical messages with their original mapping?
4. Should the engine emit **FHIR resources** as a second output channel (HL7 v2 → FHIR R4) in a later phase?

---

## 17. Appendix A — Path Token Grammar (EBNF)

```
path        = segment, { ".", segment } ;
segment     = property | repeating-getter | method-setter | leaf ;
property    = identifier ;
repeating-getter = "Get", identifier, "(?", [ tag ], ")" ;
method-setter    = "Set", identifier, "(param)" ;
leaf        = "Value" | "Data" ;
tag         = identifier ;          (* e.g. ORC, OBR, OBX, DG1, NTE *)
identifier  = letter, { letter | digit | "_" } ;
```

## 18. Appendix B — Worked Example: Outbound `ORM_O01` v2.3.1

Source DTO (excerpt):

```json
{
  "Header": {
    "MSH": {
      "SendingApplication": "CUREMD",
      "SendingFacility":    "CUREMD-LAB",
      "ReceivingApplication":"LABCORP",
      "ReceivingFacility":  "LABCORP-MAIN",
      "DateTimeOfMessage":  "2026-05-06T09:30:00",
      "MessageType":        { "MessageType": "ORM", "TriggerEvent": "O01" },
      "MessageControlID":   "MSG0001",
      "ProcessingID":       "P",
      "VersionID":          "2.3.1"
    }
  },
  "Patient":  { "PID": { "PatientName": { "first":"John","last":"Doe" }, "DateofBirth":"1980-04-12", "Sex":"M" } },
  "Orders": [{
    "Order":  { "OrderControl":"NW",
                "PlacerOrderNumber": { "EntityIdentifier":"ORD-99","NamespaceID":"CUREMD" },
                "OrderingProvider":  { "IDNumber":"NPI-123","FamilyName":"Smith","GivenName":"Alan" } },
    "Filler": { "UniversalServiceIdentifier":{ "Identifier":"CBC","Text":"Complete Blood Count","NameOfCodingSystem":"L" } },
    "Diagnoses": [ { "DiagnosisCode":{ "Identifier":"R10.9","Text":"Abdominal pain" } } ],
    "Observations": []
  }]
}
```

Resulting HL7 (encoded by NHapi after the engine fills the model):

```
MSH|^~\&|CUREMD|CUREMD-LAB|LABCORP|LABCORP-MAIN|20260506093000||ORM^O01|MSG0001|P|2.3.1
PID|||||Doe^John||19800412|M
ORC|NW|ORD-99^CUREMD||||||||||NPI-123^Smith^Alan
OBR|1|ORD-99^CUREMD||CBC^Complete Blood Count^L
DG1|1||R10.9^Abdominal pain^
```

---

## 19. Appendix C — Quick Reference Sheet

```
PARSE  : transport -> Engine.Parse(labId, msgType, hl7) -> DTO + ACK
BUILD  : domain    -> Engine.Build(labId, msgType, dto) -> framed HL7 string

KEY DECISION POINTS
  - Direction (Inbound|Outbound)            -> from HL7Messages
  - Strategy (LabOrder|LabResult|...)       -> from HL7Messages.HL7DataFillStrategyName
  - Mapping JSON                            -> from HL7Messages.NHapiMappingJson
  - Field validation                        -> from HL7Segments
  - Separators / framing                    -> from HL7Messages

NHAPI ATTRIBUTE PATH SHAPES
  Property        : MSH.SendingFacility.NamespaceID.Value
  Repeating       : PATIENT.PID.GetPatientName(?).GivenName.Value
  Group-tagged    : GetORDER(?ORC).ORC.OrderControl.Value
  Method-setter   : MSH.DateTimeOfMessage.TimeOfAnEvent.SetLongDate(param)
  Varies leaf     : GetORDER(?OBR).ORDER_DETAIL.GetOBSERVATION(?OBX).OBX.GetObservationValue(?).Data
```

---

*End of document.*
