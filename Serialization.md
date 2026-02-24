# TOON Serialization

The `TOONSerializer` module provides a fast, SIMD-accelerated text serialization format with reflection-based struct support.

## Quick Start

### Serialize Primitives and Containers

```cpp
#include "TOON/TOON.h"

// Serialize primitives and containers
FString Serialized = TOON::Serialize(42);                    // "42"
FString Serialized = TOON::Serialize(true);                  // "T"
FString Serialized = TOON::Serialize(TEXT("Hello World"));   // "\"Hello World\""

TArray<int32> Numbers = {1, 2, 3};
FString Serialized = TOON::Serialize(Numbers);               // "[1 2 3]"

TMap<FString, int32> Map;
Map.Add(TEXT("A"), 1);
Map.Add(TEXT("B"), 2);
FString Serialized = TOON::Serialize(Map);                   // "{\"A\"=1 \"B\"=2}"
```

### Deserialize

```cpp
#include "TOON/TOON.h"

int32 Value;
TOON::Deserialize(TEXT("42"), Value);

TArray<FString> Names;
TOON::Deserialize(TEXT("[\"Alice\" \"Bob\" \"Charlie\"]"), Names);
```

### Struct Serialization (Reflection-Based)

```cpp
#include "TOON/TOONStructSerializer.h"

USTRUCT()
struct FMyData
{
    GENERATED_BODY()
    
    UPROPERTY()
    FString Name;
    
    UPROPERTY()
    int32 Count;
    
    UPROPERTY(meta = (SynapseSkipSerialize))
    FString InternalData;  // Won't be serialized
    
    UPROPERTY(meta = (SynapseSerializeName = "id"))
    FGuid UniqueId;  // Serialized as "id" instead of "UniqueId"
};

// Serialize
FMyData Data;
Data.Name = TEXT("Test");
Data.Count = 42;
FString Output;
TOON::SerializeStruct(FMyData::StaticStruct(), &Data, Output);
// Result: {"Name"="Test" "Count"=42 "id"="00000000-0000-0000-0000-000000000000"}

// Deserialize
FMyData ParsedData;
TOON::DeserializeStruct(Output, FMyData::StaticStruct(), &ParsedData);
```

---

## Format Specification

TOON (Text Object Oriented Notation) uses a minimal syntax:

- **Objects**: `{ "key"=value "key2"=value2 }`
- **Arrays**: `[ value value value ]`
- **Strings**: `"text with \"escapes\""`
- **Booleans**: `T` (true) or `F` (false)
- **Numbers**: Standard decimal notation (int/float)

Key differences from JSON:
- Uses `=` instead of `:` for key-value assignment
- No commas between elements (whitespace-separated)
- Single-character boolean literals

---

## Supported Types

### Primitives
- `bool`, `int32`, `int64`, `float`, `double`
- `FString`, `FName`, `FText`
- `uint8` (byte), enums

### Containers
- `TArray<T>`
- `TMap<FString, T>`, `TMap<FName, T>`

### Special Types
- `FDateTime` (serialized as ISO 8601 string)
- `FTimespan` (serialized as seconds)
- `FGuid` (serialized as hyphenated string)
- `FInstancedStruct` (includes type information)

### Math Types
- `FVector` (serialized as `[X Y Z]`)
- `FVector2D` (serialized as `[X Y]`)
- `FVector4` (serialized as `[X Y Z W]`)
- `FRotator` (serialized as `[Pitch Yaw Roll]`)
- `FQuat` (serialized as `[X Y Z W]`)
- `FTransform` (serialized as `{"L"=[X Y Z] "R"=[X Y Z W] "S"=[X Y Z]}`)
- `FColor` (serialized as `[R G B A]` integers 0-255, or hex `"#RRGGBB"`)
- `FLinearColor` (serialized as `[R G B A]` floats 0.0-1.0, or hex `"#RRGGBB"`)

---

## UPROPERTY Meta Tags

| Meta Tag | Description |
|----------|-------------|
| `SynapseSkipSerialize` | Skip this property during serialization |
| `SynapseSkipDeserialize` | Skip this property during deserialization |
| `SynapseSerializeName="name"` | Use a custom name for (de)serialization |
| `SynapseAlwaysSerialize` | Always serialize this property, even when `bSkipDefaultValues` is enabled and the value is default |

---

## Serialization Options

### Syntax Style

TOON supports two serialization syntax styles, configurable via `TOON::FSerializationOptions`:

```cpp
#include "TOON/TOONStructSerializer.h"

USTRUCT()
struct FConfig
{
    GENERATED_BODY()
    
    UPROPERTY()
    FString Title;
    
    UPROPERTY()
    int32 MaxPlayers;
    
    UPROPERTY()
    bool bEnabled;
};

FConfig Config;
Config.Title = TEXT("My Game");
Config.MaxPlayers = 16;
Config.bEnabled = true;
FString Output;

// Standard format (default) - uses braces, quoted keys, = separator
TOON::SerializeStruct(FConfig::StaticStruct(), &Config, Output);
// Result: {"Title"="My Game" "MaxPlayers"=16 "Enabled"=T}

// Mapping format - YAML-like, unquoted keys, : separator, newline-separated
TOON::FSerializationOptions Options;
Options.SyntaxStyle = TOON::ESyntaxStyle::Mapping;
TOON::SerializeStruct(FConfig::StaticStruct(), &Config, Output, Options);
/* Result:
Title: "My Game"
MaxPlayers: 16
Enabled: T
*/

// Convenience factory for mapping options
Options = TOON::FSerializationOptions::MakeMapping();
```

**Syntax Styles:**

| Style | Format | Key Style | Separator | Entry Separator |
|-------|--------|-----------|-----------|-----------------|
| `Standard` (default) | `{"Key"=value "Key2"=value2}` | Quoted | `=` | Space |
| `Mapping` | `Key: value\nKey2: value2` | Unquoted | `:` | Newline |

**Nested Objects:**

By default, nested objects and arrays always use standard TOON format, even when the root uses mapping style:

```cpp
// With Mapping style
/*
Items: [{"Name"="Sword" "Count"=1} {"Name"="Shield" "Count"=2}]
Settings: {"Volume"=0.8 "Fullscreen"=T}
*/
```

For fully recursive mapping style (advanced), enable `bRecursiveMappingStyle`:

```cpp
Options.bRecursiveMappingStyle = true;
Options = TOON::FSerializationOptions::MakeMapping(true); // Convenience
```

**Auto-Detection on Deserialization:**

`DeserializeStruct` automatically detects the format based on the first character:
- Starts with `{` → Standard format
- Otherwise → Mapping format

```cpp
// Both work without explicitly specifying format
FConfig Parsed;
TOON::DeserializeStruct(StandardFormatString, FConfig::StaticStruct(), &Parsed);
TOON::DeserializeStruct(MappingFormatString, FConfig::StaticStruct(), &Parsed);
```

**Legacy Functions:**

`SerializeStructAsMapping` and `DeserializeStructFromMapping` are still available for backwards compatibility, but internally delegate to the main functions with mapping options.

### Root-Level Mapping Format

For configuration files or simpler formats, use the mapping serialization style:

```cpp
#include "TOON/TOONStructSerializer.h"

USTRUCT()
struct FConfig
{
    GENERATED_BODY()
    
    UPROPERTY()
    FString Title;
    
    UPROPERTY()
    int32 MaxPlayers;
    
    UPROPERTY()
    bool bEnabled;
    
    UPROPERTY()
    TArray<int32> Scores;
};

FConfig Config;
Config.Title = TEXT("A perfect meadow");
Config.MaxPlayers = 24;
Config.bEnabled = true;
Config.Scores = {1, 2, 3, 4, 5};
FString Output;

TOON::FSerializationOptions Options;
Options.SyntaxStyle = TOON::ESyntaxStyle::Mapping;
TOON::SerializeStruct(FConfig::StaticStruct(), &Config, Output, Options);

/* Output:
Title: "A perfect meadow"
MaxPlayers: 24
Enabled: T
Scores: [1 2 3 4 5]
*/
```

The mapping format features:
- Unquoted keys
- `:` separator instead of `=`
- One property per line
- Nested objects/arrays still use standard TOON format
- Comment support with `#` prefix
- Automatic 'b' prefix stripping for boolean names (configurable)

### Boolean Property Naming

Unreal convention uses 'bPropertyName' for boolean properties. TOON can automatically convert these to cleaner names during serialization:

```cpp
#include "TOON/TOONStructSerializer.h"

USTRUCT()
struct FSettings
{
    GENERATED_BODY()
    
    UPROPERTY()
    bool bEnabled;       // Will become "Enabled" (default)
    
    UPROPERTY()
    bool bIsVisible;     // Will become "IsVisible"
    
    UPROPERTY()
    bool HasFlag;        // Unchanged (no 'b' prefix)
};

// Default behavior: Strip 'b' prefix, keep PascalCase
FSettings Settings;
Settings.bEnabled = true;
FString Output;
TOON::SerializeStruct(FSettings::StaticStruct(), &Settings, Output);
// Result: {"Enabled"=T "IsVisible"=F "HasFlag"=F}

// Alternative: Strip 'b' prefix, use camelCase
TOON::FSerializationOptions Options;
Options.BooleanNameStyle = TOON::EBooleanNameStyle::StripBPrefixCamelCase;
TOON::SerializeStruct(FSettings::StaticStruct(), &Settings, Output, Options);
// Result: {"enabled"=T "isVisible"=F "HasFlag"=F}

// Keep original names
Options.BooleanNameStyle = TOON::EBooleanNameStyle::KeepOriginal;
TOON::SerializeStruct(FSettings::StaticStruct(), &Settings, Output, Options);
// Result: {"bEnabled"=T "bIsVisible"=F "HasFlag"=F}
```

**Boolean Name Styles:**

| Style | Example | Description |
|-------|---------|-------------|
| `StripBPrefix` (default) | `bEnabled` → `Enabled` | Strips 'b' prefix, keeps PascalCase (Unreal style) |
| `StripBPrefixCamelCase` | `bEnabled` → `enabled` | Strips 'b' prefix, converts to camelCase |
| `KeepOriginal` | `bEnabled` → `bEnabled` | No transformation, keeps original name |

**Notes:**
- Only affects boolean properties (`UPROPERTY()` of type `bool`)
- Only transforms names starting with 'b' followed by an uppercase letter
- `SynapseSerializeName` meta tag takes priority over automatic transformation
- Deserialization uses the same options to match property names

### Enum Serialization Style

Control how enum values are serialized with `EEnumStyle`:

```cpp
UENUM()
enum class EMovementState : uint8
{
    Idle,
    Walking,
    Running,
    Jumping
};

USTRUCT()
struct FCharacterData
{
    GENERATED_BODY()
    
    UPROPERTY()
    EMovementState MovementState = EMovementState::Running;
};

FCharacterData Data;
FString Output;

// AsInteger (default) - compact, fast
TOON::SerializeStruct(FCharacterData::StaticStruct(), &Data, Output);
// Result: {"MovementState"=2}

// AsName - human-readable, just the value name
TOON::FSerializationOptions Options;
Options.EnumStyle = TOON::EEnumStyle::AsName;
TOON::SerializeStruct(FCharacterData::StaticStruct(), &Data, Output, Options);
// Result: {"MovementState"="Running"}

// AsQualifiedName - includes enum type
Options.EnumStyle = TOON::EEnumStyle::AsQualifiedName;
TOON::SerializeStruct(FCharacterData::StaticStruct(), &Data, Output, Options);
// Result: {"MovementState"="EMovementState::Running"}
```

**Enum Styles:**

| Style | Output | Use Case |
|-------|--------|----------|
| `AsInteger` (default) | `2` | Compact, fast, stable across name changes |
| `AsName` | `"Running"` | Human-readable, good for config files |
| `AsQualifiedName` | `"EMovementState::Running"` | Unambiguous, good for debugging |

**Notes:**
- Deserialization auto-detects the format (integer or string)
- String names work with or without the enum type prefix
- Unknown enum names log a warning and default to 0

### Color Serialization Style

Control how `FColor` and `FLinearColor` values are serialized with `EColorStyle`:

```cpp
#include "TOON/TOONStructSerializer.h"

USTRUCT()
struct FUITheme
{
    GENERATED_BODY()
    
    UPROPERTY()
    FColor BackgroundColor = FColor(30, 30, 30, 255);
    
    UPROPERTY()
    FColor AccentColor = FColor(0, 120, 215, 255);
    
    UPROPERTY()
    FLinearColor HighlightColor = FLinearColor(1.0f, 0.8f, 0.0f, 1.0f);
};

FUITheme Theme;
FString Output;

// AsArray (default) - compact numeric format
TOON::SerializeStruct(FUITheme::StaticStruct(), &Theme, Output);
// Result: {"BackgroundColor"=[30 30 30 255] "AccentColor"=[0 120 215 255] "HighlightColor"=[1 0.8 0 1]}

// AsHex - always includes alpha
TOON::FSerializationOptions Options;
Options.ColorStyle = TOON::EColorStyle::AsHex;
TOON::SerializeStruct(FUITheme::StaticStruct(), &Theme, Output, Options);
// Result: {"BackgroundColor"="#1E1E1EFF" "AccentColor"="#0078D7FF" "HighlightColor"="#FFCC00FF"}

// AsHexOptionalAlpha - omits alpha if fully opaque (255 or 1.0)
Options.ColorStyle = TOON::EColorStyle::AsHexOptionalAlpha;
TOON::SerializeStruct(FUITheme::StaticStruct(), &Theme, Output, Options);
// Result: {"BackgroundColor"="#1E1E1E" "AccentColor"="#0078D7" "HighlightColor"="#FFCC00"}
```

**Color Styles:**

| Style | Output | Description |
|-------|--------|-------------|
| `AsArray` (default) | `[R G B A]` | Numeric array (integers for FColor, floats for FLinearColor) |
| `AsHex` | `"#RRGGBBAA"` | Always 8-digit hex with alpha |
| `AsHexOptionalAlpha` | `"#RRGGBB"` or `"#RRGGBBAA"` | 6-digit if alpha is 255, otherwise 8-digit |

**Notes:**
- Deserialization auto-detects the format (array or hex string)
- Hex format uses uppercase letters
- FLinearColor is converted to sRGB for hex output (same as `ToFColor(true)`)
- Both `#RRGGBB` and `#RRGGBBAA` formats are accepted on deserialization

### Skipping Default Values

Enable `bSkipDefaultValues` to omit properties that have their default values, significantly reducing output size for sparse data:

```cpp
#include "TOON/TOONStructSerializer.h"

USTRUCT()
struct FPlayerData
{
    GENERATED_BODY()
    
    UPROPERTY()
    FString Name;
    
    UPROPERTY()
    int32 Score = 0;
    
    UPROPERTY()
    int32 Level = 1;
    
    UPROPERTY()
    bool bIsActive = false;
    
    UPROPERTY()
    TMap<FString, int32> Inventory;
};

FPlayerData Player;
Player.Name = TEXT("Alice");
Player.Score = 1000;
// Level stays at default (1)
// bIsActive stays at default (false)
Player.Inventory.Add(TEXT("Sword"), 1);
Player.Inventory.Add(TEXT("Shield"), 0);  // Zero value
FString Output;

// Without bSkipDefaultValues (default)
TOON::SerializeStruct(FPlayerData::StaticStruct(), &Player, Output);
// Result: {"Name"="Alice" "Score"=1000 "Level"=1 "IsActive"=F "Inventory"={"Sword"=1 "Shield"=0}}

// With bSkipDefaultValues enabled
TOON::FSerializationOptions Options;
Options.bSkipDefaultValues = true;
TOON::SerializeStruct(FPlayerData::StaticStruct(), &Player, Output, Options);
// Result: {"Name"="Alice" "Score"=1000 "Inventory"={"Sword"=1}}
// - Level omitted (equals default value 1)
// - IsActive omitted (equals default value false)
// - Shield omitted (map value is zero)
```

**How Defaults Are Determined:**

| Type | Default Value |
|------|---------------|
| Structs | Compared against default-constructed instance |
| Map values | Compared against zero-initialized value (0, empty string, etc.) |
| Arrays | All elements are serialized (no default skipping for array elements) |

**Notes:**
- Deserialization still works correctly - missing properties keep their current values
- Useful for save games, network replication, and configuration diffs
- Can be combined with other options like `ESyntaxStyle::Mapping`

---

## Template Helpers

For cleaner, type-safe code, use the template helpers that infer struct type automatically:

```cpp
#include "TOON/TOONStructSerializer.h"

USTRUCT()
struct FPlayerState
{
    GENERATED_BODY()
    
    UPROPERTY()
    FString PlayerName;
    
    UPROPERTY()
    int32 Health = 100;
    
    UPROPERTY()
    FVector Position;
};

FPlayerState State;
State.PlayerName = TEXT("Alice");
State.Health = 85;
State.Position = FVector(100.0, 200.0, 50.0);

// Serialize - returns FString directly
FString Output = TOON::Serialize(State);
// Result: {"PlayerName"="Alice" "Health"=85 "Position"=[100 200 50]}

// Serialize to existing string (returns bool)
FString ExistingOutput;
bool bSuccess = TOON::Serialize(State, ExistingOutput);

// Deserialize - populates existing struct (returns bool)
FPlayerState Parsed;
bSuccess = TOON::Deserialize(Output, Parsed);

// Deserialize - returns new struct directly
FPlayerState DirectParsed = TOON::Deserialize<FPlayerState>(Output);

// With custom options
TOON::FSerializationOptions Options;
Options.SyntaxStyle = TOON::ESyntaxStyle::Mapping;
FString MappingOutput = TOON::Serialize(State, Options);
```

**Template Helper Summary:**

| Function | Return | Description |
|----------|--------|-------------|
| `Serialize<T>(Data)` | `FString` | Serialize and return result |
| `Serialize<T>(Data, Out)` | `bool` | Serialize to existing string |
| `Deserialize<T>(In, Out)` | `bool` | Deserialize into existing struct |
| `Deserialize<T>(In)` | `T` | Deserialize and return new struct |
| `Deserialize<T>(In, Out, Error)` | `bool` | Deserialize with error info |

---

## Error Handling

Get detailed error information when deserialization fails:

```cpp
#include "TOON/TOONStructSerializer.h"

FPlayerState Parsed;
TOON::FParseError Error;

bool bSuccess = TOON::Deserialize(InvalidInput, Parsed, Error);
if (!bSuccess && Error.HasError())
{
    UE_LOG(LogTemp, Error, TEXT("Parse error: %s"), *Error.ToString());
    // Output: "Parse error: Line 3, Col 15: Expected '=' after property name (property: Health)"
    
    // Access individual fields
    UE_LOG(LogTemp, Error, TEXT("Line: %d, Column: %d"), Error.Line, Error.Column);
    UE_LOG(LogTemp, Error, TEXT("Message: %s"), *Error.Message);
    UE_LOG(LogTemp, Error, TEXT("Property: %s"), *Error.PropertyName);
}

// Or use the non-template function
TOON::DeserializeStructWithError(InvalidInput, FPlayerState::StaticStruct(), &Parsed, Error);
```

**FParseError Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `bHasError` | `bool` | Whether an error occurred |
| `Message` | `FString` | Human-readable error description |
| `Line` | `int32` | Line number (1-based) |
| `Column` | `int32` | Column position (1-based) |
| `Token` | `FString` | Problematic token, if available |
| `PropertyName` | `FString` | Property being parsed when error occurred |

---

## Comment Preservation

Preserve comments during round-trip editing of TOON files:

```cpp
#include "TOON/TOONStructSerializer.h"

USTRUCT()
struct FGameConfig
{
    GENERATED_BODY()
    
    UPROPERTY()
    FString ServerName;
    
    UPROPERTY()
    int32 MaxPlayers = 16;
    
    UPROPERTY()
    bool bEnablePvP = true;
};

// Original config file content with comments
FString ConfigInput = TEXT(R"(
# Server Configuration
# Last updated: 2024-01-15

ServerName: "My Awesome Server"
MaxPlayers: 32  # Increased for weekend event
EnablePvP: T
)");

// Deserialize while preserving comments
FGameConfig Config;
TOON::FCommentMap Comments;
TOON::DeserializeStructPreservingComments(ConfigInput, FGameConfig::StaticStruct(), &Config, Comments);

// Modify the config
Config.MaxPlayers = 64;

// Serialize with preserved comments
TOON::FSerializationOptions Options;
Options.SyntaxStyle = TOON::ESyntaxStyle::Mapping;
Options.CommentsToWrite = &Comments;
FString Output;
TOON::SerializeStruct(FGameConfig::StaticStruct(), &Config, Output, Options);

/* Output preserves the comments:
# Server Configuration
# Last updated: 2024-01-15

ServerName: "My Awesome Server"
MaxPlayers: 64 # Increased for weekend event
EnablePvP: T
*/
```

**Comment Types:**

| Type | Position | Storage |
|------|----------|---------|
| Header comments | Before any property | Empty string key `""` in FCommentMap |
| Leading comments | Lines before a property | Property name key |
| Trailing comments | Same line after value | Property name key (with `bIsTrailing = true`) |

---

## Performance

The parser uses SIMD instructions (SSE2/AVX2) for:
- Whitespace skipping (processes 16-32 bytes at a time)
- String scanning for quotes and escape characters

This provides significant speedups for parsing large documents.
