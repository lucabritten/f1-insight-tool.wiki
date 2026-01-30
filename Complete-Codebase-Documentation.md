# F1 Insight Tool - Complete Codebase Documentation

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Architecture](#2-architecture)
3. [Getting Started](#3-getting-started)
4. [Package Structure](#4-package-structure)
5. [Configuration Classes](#5-configuration-classes)
6. [Domain Layer](#6-domain-layer)
7. [API Layer](#7-api-layer)
8. [Repository Layer](#8-repository-layer)
9. [Service Layer](#9-service-layer)
10. [CLI Layer](#10-cli-layer)
11. [Utility Classes](#11-utility-classes)
12. [Exception Classes](#12-exception-classes)
13. [Database Schema](#13-database-schema)
14. [Dependencies](#14-dependencies)

---

## 1. Project Overview

**F1 Insight Tool** is a command-line application for accessing and analyzing Formula 1 race data. It fetches data from the [OpenF1 API](https://api.openf1.org), caches it locally in a SQLite database, and provides various commands to query driver information, weather conditions, lap times, and generate PDF session reports.

### Key Features

- **Driver Information**: Look up driver details by name and year
- **Weather Data**: Retrieve averaged weather conditions for any session
- **Lap Times**: View all laps for a driver in a session
- **Fastest Laps**: Find the fastest lap(s) in any session
- **Session Reports**: Generate comprehensive PDF reports with results, weather, and lap time charts

### Technical Stack

| Component | Technology |
|-----------|------------|
| Language | Java 21 |
| Build Tool | Maven 3.9+ |
| CLI Framework | PicoCLI 4.7.7 |
| HTTP Client | OkHttp3 5.2.0 |
| JSON Processing | Jackson 2.17.1 |
| Database | SQLite 3.45.1 |
| SQL DSL | jOOQ 3.19.7 |
| PDF Generation | Apache PDFBox 2.0.30 |
| Charting | XChart 3.8.7 |
| Testing | JUnit 5.14.1, Mockito 5.18.0, AssertJ 3.27.6 |

---

## 2. Architecture

The application follows a **layered architecture** with clear separation of concerns:

```
+----------------------------------------------------------+
|                    CLI Layer (PicoCLI)                    |
|   F1CLI, DriverCommand, WeatherCommand, LapCommand, etc.  |
+----------------------------------------------------------+
                            |
                            v
+----------------------------------------------------------+
|                    Service Layer                          |
|   DriverService, WeatherService, LapService, etc.         |
|   (Business logic, caching strategy, data aggregation)    |
+----------------------------------------------------------+
                            |
              +-------------+-------------+
              |                           |
              v                           v
+-------------------------+   +---------------------------+
|    Repository Layer     |   |      API Client Layer     |
|   JooqDriverRepo, etc.  |   |   DriverClient, etc.      |
|   (Local SQLite DB)     |   |   (OpenF1 REST API)       |
+-------------------------+   +---------------------------+
```

### Design Patterns Used

| Pattern | Usage |
|---------|-------|
| **Service Locator** | `ApplicationContext` provides centralized service wiring |
| **Repository** | Abstract database access behind interfaces |
| **DTO (Data Transfer Object)** | Separate API response objects from domain objects |
| **Cache-First Strategy** | Services check local DB before calling external API |
| **Interface Segregation** | Each component has a dedicated interface |

### Data Flow

1. User invokes a CLI command (e.g., `driver-info`)
2. CLI command delegates to the appropriate service
3. Service checks local SQLite database via repository
4. If data not found, service calls OpenF1 API via client
5. API response is persisted to local database
6. Domain object is returned and formatted for display

---

## 3. Getting Started

### Prerequisites

- Java 21 or higher
- Maven 3.9 or higher

### Building the Project

```bash
# Compile and package
mvn clean package

# Run the application
java -jar target/f1-insight-tool-1.0-SNAPSHOT.jar [command] [options]
```

### Available Commands

```bash
# Get help
java -jar target/f1-insight-tool-1.0-SNAPSHOT.jar --help

# Driver information
java -jar target/f1-insight-tool-1.0-SNAPSHOT.jar driver-info -fn Max -ln Verstappen -y 2024

# Weather information
java -jar target/f1-insight-tool-1.0-SNAPSHOT.jar weather-info -l Monza -y 2024 -sn Race

# Lap times for a driver
java -jar target/f1-insight-tool-1.0-SNAPSHOT.jar lap-info -l Monza -y 2024 -sn Race -d 1

# Fastest laps in a session
java -jar target/f1-insight-tool-1.0-SNAPSHOT.jar fastest-lap -l Monza -y 2024 -sn Race -tl 5

# Generate session report PDF
java -jar target/f1-insight-tool-1.0-SNAPSHOT.jar session-report -l Monza -y 2024 -sn Race -td 10
```

### Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 2 | Business logic error (entity not found, invalid input) |

---

## 4. Package Structure

```
htwsaar.nordpol/
├── App.java                          # Application entry point
├── api/                              # API client layer
│   ├── BaseClient.java               # Abstract HTTP client
│   ├── dto/                          # Data Transfer Objects
│   │   ├── DriverDto.java
│   │   ├── LapDto.java
│   │   ├── MeetingDto.java
│   │   ├── SessionDto.java
│   │   ├── SessionResultDto.java
│   │   └── WeatherDto.java
│   ├── driver/
│   │   └── DriverClient.java
│   ├── lap/
│   │   ├── ILapClient.java
│   │   └── LapClient.java
│   ├── meeting/
│   │   ├── IMeetingClient.java
│   │   └── MeetingClient.java
│   ├── session/
│   │   ├── ISessionClient.java
│   │   └── SessionClient.java
│   ├── sessionresult/
│   │   └── SessionResultClient.java
│   └── weather/
│       ├── IWeatherClient.java
│       └── WeatherClient.java
├── cli/                              # CLI command layer
│   ├── F1CLI.java                    # Root command
│   ├── DriverCommand.java
│   ├── FastestLapCommand.java
│   ├── LapCommand.java
│   ├── SessionReportCommand.java
│   ├── WeatherCommand.java
│   ├── converter/
│   │   └── SessionNameConverter.java
│   └── view/                         # View models for display
│       ├── FastestLapsWithContext.java
│       ├── LapsWithContext.java
│       ├── SessionResultWithContext.java
│       └── WeatherWithContext.java
├── config/                           # Configuration classes
│   ├── ApplicationContext.java       # Dependency injection
│   ├── DatabaseInitializer.java      # Schema initialization
│   └── JooqConfig.java               # jOOQ configuration
├── domain/                           # Domain model (records)
│   ├── Driver.java
│   ├── Lap.java
│   ├── Meeting.java
│   ├── Session.java
│   ├── SessionName.java              # Enum
│   ├── SessionReport.java
│   ├── SessionResult.java
│   └── Weather.java
├── exception/                        # Custom exceptions
│   ├── DriverNotFoundException.java
│   ├── LapNotFoundException.java
│   ├── MeetingNotFoundException.java
│   ├── SessionNotFoundException.java
│   └── WeatherNotFoundException.java
├── repository/                       # Data access layer
│   ├── driver/
│   │   ├── IDriverRepo.java
│   │   └── JooqDriverRepo.java
│   ├── lap/
│   │   ├── ILapRepo.java
│   │   └── JooqLapRepo.java
│   ├── meeting/
│   │   ├── IMeetingRepo.java
│   │   └── JooqMeetingRepo.java
│   ├── session/
│   │   ├── ISessionRepo.java
│   │   └── JooqSessionRepo.java
│   ├── sessionresult/
│   │   └── JooqSessionResultRepo.java
│   └── weather/
│       ├── IWeatherRepo.java
│       └── JooqWeatherRepo.java
├── service/                          # Business logic layer
│   ├── CacheService.java             # Reusable cache logic
│   ├── driver/
│   │   ├── IDriverService.java
│   │   └── DriverService.java
│   ├── lap/
│   │   ├── ILapService.java
│   │   └── LapService.java
│   ├── meeting/
│   │   ├── IMeetingService.java
│   │   └── MeetingService.java
│   ├── report/
│   │   └── SessionReportService.java
│   ├── session/
│   │   ├── ISessionService.java
│   │   └── SessionService.java
│   ├── sessionResult/
│   │   └── SessionResultService.java
│   └── weather/
│       ├── IWeatherService.java
│       └── WeatherService.java
└── util/                             # Utility classes
    ├── Formatter.java                # CLI output formatting
    ├── Mapper.java                   # DTO to domain mapping
    └── SessionReportRenderer.java    # PDF generation
```

---

## 5. Configuration Classes

### App.java
**Location**: `src/main/java/htwsaar/nordpol/App.java`

The main entry point for the application.

```java
public class App {
    public static void main(String[] args) {
        new DatabaseInitializer().run();
        CommandLine commandLine = new CommandLine(new F1CLI());
        int exitCode = commandLine.execute(args);
        System.exit(exitCode);
    }
}
```

**Responsibilities**:
- Initialize the SQLite database schema
- Create PicoCLI command line instance
- Execute the requested command
- Return appropriate exit code

---

### ApplicationContext.java
**Location**: `src/main/java/htwsaar/nordpol/config/ApplicationContext.java`

A lightweight dependency injection container that wires together all application services.

**Key Methods**:

| Method | Returns | Description |
|--------|---------|-------------|
| `driverService()` | `DriverService` | Creates driver service with repository and client |
| `meetingService()` | `MeetingService` | Creates meeting service |
| `sessionService()` | `SessionService` | Creates session service |
| `weatherService()` | `WeatherService` | Creates weather service |
| `lapService()` | `LapService` | Creates lap service |
| `sessionResultService()` | `SessionResultService` | Creates session result service |
| `sessionReportService()` | `SessionReportService` | Creates session report service |

**Design Notes**:
- Uses a private constructor to prevent instantiation
- All methods are static factory methods
- Creates new instances on each call (no singleton pattern)
- Centralizes object creation to keep CLI commands clean

---

### DatabaseInitializer.java
**Location**: `src/main/java/htwsaar/nordpol/config/DatabaseInitializer.java`

Responsible for creating the SQLite database schema on first run.

```java
public final class DatabaseInitializer {
    public void run() {
        try (Connection connection = DriverManager.getConnection("jdbc:sqlite:f1data.db")) {
            if (JooqConfig.schemaNeedsInitialization(connection)) {
                JooqConfig.initializeSchema(connection);
            }
        } catch (Exception e) {
            throw new RuntimeException("Failed to initialize database", e);
        }
    }
}
```

**Behavior**:
- Connects to `f1data.db` (creates if not exists)
- Checks if required tables exist
- Executes `schema.sql` if tables are missing
- Can also be run standalone via `main()` method

---

### JooqConfig.java
**Location**: `src/main/java/htwsaar/nordpol/config/JooqConfig.java`

Provides jOOQ DSLContext configuration and schema management utilities.

**Key Methods**:

| Method | Description |
|--------|-------------|
| `createContext()` | Creates a jOOQ DSLContext connected to SQLite |
| `initializeSchema(Connection)` | Executes DDL statements from schema.sql |
| `schemaNeedsInitialization(Connection)` | Checks if tables need to be created |
| `readSchemaSql()` | Reads the schema.sql resource file |

**Implementation Details**:
- Database file: `f1data.db` in the working directory
- Enables foreign keys with `PRAGMA foreign_keys=ON`
- Handles "already exists" errors gracefully
- Extracts table names using regex pattern matching

---

## 6. Domain Layer

All domain objects are implemented as Java **records** for immutability and conciseness.

### Driver.java
**Location**: `src/main/java/htwsaar/nordpol/domain/Driver.java`

Represents a Formula 1 driver.

```java
public record Driver(
    String firstName,
    String lastName,
    int driverNumber,
    String teamName
) {}
```

| Field | Type | Description |
|-------|------|-------------|
| `firstName` | String | Driver's first name (e.g., "Max") |
| `lastName` | String | Driver's last name (e.g., "Verstappen") |
| `driverNumber` | int | Racing number (e.g., 1, 44) |
| `teamName` | String | Team name (e.g., "Red Bull Racing") |

---

### Meeting.java
**Location**: `src/main/java/htwsaar/nordpol/domain/Meeting.java`

Represents an F1 race weekend (Grand Prix).

```java
public record Meeting(
    int meetingKey,
    String countryCode,
    String countryName,
    String location,
    String meetingName,
    int year
) {}
```

| Field | Type | Description |
|-------|------|-------------|
| `meetingKey` | int | Unique identifier from OpenF1 API |
| `countryCode` | String | ISO country code (e.g., "IT") |
| `countryName` | String | Full country name (e.g., "Italy") |
| `location` | String | City/circuit name (e.g., "Monza") |
| `meetingName` | String | Official GP name (e.g., "Italian Grand Prix") |
| `year` | int | Season year |

---

### Session.java
**Location**: `src/main/java/htwsaar/nordpol/domain/Session.java`

Represents a session within a race weekend.

```java
public record Session(
    int sessionKey,
    int meetingKey,
    SessionName sessionName,
    String sessionType
) {}
```

| Field | Type | Description |
|-------|------|-------------|
| `sessionKey` | int | Unique session identifier |
| `meetingKey` | int | Parent meeting identifier |
| `sessionName` | SessionName | Enum value for session type |
| `sessionType` | String | Raw session type string |

---

### SessionName.java
**Location**: `src/main/java/htwsaar/nordpol/domain/SessionName.java`

Enum representing all possible F1 session types with aliases for flexible parsing.

```java
public enum SessionName {
    PRACTICE1("Practice 1", "FP1"),
    PRACTICE2("Practice 2", "FP2"),
    PRACTICE3("Practice 3", "FP3"),
    QUALIFYING("Qualifying", "Quali"),
    SPRINT_SHOOTOUT("Sprint Shootout", "SprintQuali"),
    SPRINT("Sprint", "Sprint"),
    RACE("Race", "GP");

    // ...
}
```

**Key Methods**:

| Method | Description |
|--------|-------------|
| `dbValue()` | Returns the database/display value |
| `displayName()` | Same as dbValue() |
| `fromString(String)` | Parses string to enum (supports aliases) |

**Supported Aliases**:
- `FP1`, `FP2`, `FP3` for practice sessions
- `Quali` for Qualifying
- `SprintQuali` for Sprint Shootout
- `GP` for Race

---

### Lap.java
**Location**: `src/main/java/htwsaar/nordpol/domain/Lap.java`

Represents a single lap with timing data.

```java
public record Lap(
    int driverNumber,
    int lapNumber,
    int sessionKey,
    double durationSector1,
    double durationSector2,
    double durationSector3,
    double lapDuration,
    boolean isPitOutLap
) {}
```

| Field | Type | Description |
|-------|------|-------------|
| `driverNumber` | int | Driver's racing number |
| `lapNumber` | int | Lap number in the session |
| `sessionKey` | int | Session identifier |
| `durationSector1` | double | Sector 1 time in seconds |
| `durationSector2` | double | Sector 2 time in seconds |
| `durationSector3` | double | Sector 3 time in seconds |
| `lapDuration` | double | Total lap time in seconds |
| `isPitOutLap` | boolean | True if this is a pit exit lap |

---

### Weather.java
**Location**: `src/main/java/htwsaar/nordpol/domain/Weather.java`

Represents averaged weather conditions for a session.

```java
public record Weather(
    int sessionKey,
    int meetingKey,
    double avgAirTemperature,
    double avgHumidity,
    boolean isRainfall,
    double avgTrackTemperature,
    double avgWindDirection,
    double avgWindSpeed
) {}
```

| Field | Type | Description |
|-------|------|-------------|
| `sessionKey` | int | Session identifier |
| `meetingKey` | int | Meeting identifier |
| `avgAirTemperature` | double | Air temperature in Celsius |
| `avgHumidity` | double | Humidity percentage |
| `isRainfall` | boolean | True if rain occurred |
| `avgTrackTemperature` | double | Track surface temperature in Celsius |
| `avgWindDirection` | double | Wind direction in degrees |
| `avgWindSpeed` | double | Wind speed in m/s |

---

### SessionResult.java
**Location**: `src/main/java/htwsaar/nordpol/domain/SessionResult.java`

Represents a driver's result in a session.

```java
public record SessionResult(
    int driverNumber,
    int position,
    List<String> gapToLeader,
    List<Double> duration,
    boolean dnf,
    boolean dsq,
    boolean dns
) {}
```

| Field | Type | Description |
|-------|------|-------------|
| `driverNumber` | int | Driver's racing number |
| `position` | int | Finishing position (0 if unknown) |
| `gapToLeader` | List<String> | Gap times (Q1/Q2/Q3 for qualifying, single for race) |
| `duration` | List<Double> | Lap times (Q1/Q2/Q3 for qualifying) |
| `dnf` | boolean | Did Not Finish |
| `dsq` | boolean | Disqualified |
| `dns` | boolean | Did Not Start |

---

### SessionReport.java
**Location**: `src/main/java/htwsaar/nordpol/domain/SessionReport.java`

Aggregate object containing all data needed for a PDF session report.

```java
public record SessionReport(
    String meetingName,
    SessionName sessionName,
    int year,
    String location,
    WeatherWithContext weather,
    SessionResultWithContext sessionResults,
    Map<Driver, List<Lap>> lapSeriesByDriver
) {}
```

| Field | Type | Description |
|-------|------|-------------|
| `meetingName` | String | Grand Prix name |
| `sessionName` | SessionName | Session type |
| `year` | int | Season year |
| `location` | String | Circuit location |
| `weather` | WeatherWithContext | Weather data with context |
| `sessionResults` | SessionResultWithContext | Session results with context |
| `lapSeriesByDriver` | Map<Driver, List<Lap>> | Lap data for each driver |

---

## 7. API Layer

### BaseClient.java
**Location**: `src/main/java/htwsaar/nordpol/api/BaseClient.java`

Abstract base class for all API clients providing HTTP functionality.

```java
public abstract class BaseClient {
    protected final OkHttpClient okHttpClient;
    protected final ObjectMapper objectMapper;
    protected final String baseUrl;

    protected BaseClient(String baseUrl) { ... }
    protected BaseClient() { this("https://api.openf1.org/v1"); }

    protected <T> Optional<T> fetchSingle(String path, Map<String, ?> queries, Class<T[]> responseType);
    protected <T> List<T> fetchList(String path, Map<String, ?> queries, Class<T[]> responseType);
}
```

**Features**:
- Default base URL: `https://api.openf1.org/v1`
- Configurable timeouts (10s call, 5s connect, 10s read/write)
- Automatic rate limit handling (retries after 429 response)
- JSON deserialization with Jackson ObjectMapper
- Query parameter building with URL encoding

**Key Methods**:

| Method | Description |
|--------|-------------|
| `fetchSingle()` | Fetch a single item, returns Optional |
| `fetchList()` | Fetch multiple items, returns List |

---

### DriverClient.java
**Location**: `src/main/java/htwsaar/nordpol/api/driver/DriverClient.java`

API client for driver-related queries.

**Methods**:

| Method | Parameters | Returns |
|--------|------------|---------|
| `getDriverByName()` | firstName, lastName, meetingKey | `Optional<DriverDto>` |
| `getDriverByNumberAndMeetingKey()` | number, meetingKey | `Optional<DriverDto>` |
| `getDriverByNumber()` | number | `Optional<DriverDto>` |
| `getDriversByMeetingKey()` | meetingKey | `List<DriverDto>` |

---

### MeetingClient.java
**Location**: `src/main/java/htwsaar/nordpol/api/meeting/MeetingClient.java`

API client for meeting/Grand Prix queries. Implements `IMeetingClient`.

**Methods**:

| Method | Parameters | Returns |
|--------|------------|---------|
| `getMeetingByYearAndLocation()` | year, location | `Optional<MeetingDto>` |
| `getMeetingsByYear()` | year | `List<MeetingDto>` |

---

### SessionClient.java
**Location**: `src/main/java/htwsaar/nordpol/api/session/SessionClient.java`

API client for session queries. Implements `ISessionClient`.

**Methods**:

| Method | Parameters | Returns |
|--------|------------|---------|
| `getSessionByMeetingKeyAndsessionName()` | meetingKey, sessionName | `Optional<SessionDto>` |

---

### WeatherClient.java
**Location**: `src/main/java/htwsaar/nordpol/api/weather/WeatherClient.java`

API client for weather data queries. Implements `IWeatherClient`.

**Methods**:

| Method | Parameters | Returns |
|--------|------------|---------|
| `getWeatherDataByMeetingKeyAndSessionKey()` | meetingKey, sessionKey | `List<WeatherDto>` |

**Note**: Returns a list because the API provides multiple weather readings throughout a session. The service layer aggregates these into averages.

---

### LapClient.java
**Location**: `src/main/java/htwsaar/nordpol/api/lap/LapClient.java`

API client for lap timing data. Implements `ILapClient`.

**Methods**:

| Method | Parameters | Returns |
|--------|------------|---------|
| `getLapsBySessionKeyAndDriverNumber()` | sessionKey, driverNumber | `List<LapDto>` |
| `getLapsBySessionKey()` | sessionKey | `List<LapDto>` |

---

### SessionResultClient.java
**Location**: `src/main/java/htwsaar/nordpol/api/sessionresult/SessionResultClient.java`

API client for session results.

**Methods**:

| Method | Parameters | Returns |
|--------|------------|---------|
| `getSessionResultBySessionKey()` | sessionKey | `List<SessionResultDto>` |

---

### DTO Classes

All DTOs are located in `src/main/java/htwsaar/nordpol/api/dto/` and are implemented as Java records with `@JsonIgnoreProperties(ignoreUnknown = true)` to handle API response changes gracefully.

#### DriverDto.java
```java
public record DriverDto(
    String first_name,
    String last_name,
    int driver_number,
    String team_name
) {}
```

#### MeetingDto.java
```java
public record MeetingDto(
    String country_code,
    String country_name,
    String location,
    int meeting_key,
    String meeting_name,
    int year
) {}
```

#### SessionDto.java
```java
public record SessionDto(
    int meeting_key,
    int session_key,
    String session_name,
    String session_type
) {}
```

#### WeatherDto.java
```java
public record WeatherDto(
    int session_key,
    int meeting_key,
    double air_temperature,
    double humidity,
    int rainfall,
    double track_temperature,
    double wind_direction,
    double wind_speed
) {}
```

#### LapDto.java
```java
public record LapDto(
    int driver_number,
    int session_key,
    int lap_number,
    double duration_sector_1,
    double duration_sector_2,
    double duration_sector_3,
    double lap_duration,
    boolean is_pit_out_lap
) {}
```

#### SessionResultDto.java
```java
public record SessionResultDto(
    int session_key,
    @JsonFormat(with = JsonFormat.Feature.ACCEPT_SINGLE_VALUE_AS_ARRAY)
    List<String> gap_to_leader,
    int driver_number,
    boolean dnf,
    boolean dns,
    boolean dsq,
    @JsonFormat(with = JsonFormat.Feature.ACCEPT_SINGLE_VALUE_AS_ARRAY)
    List<Double> duration,
    Integer position
) {}
```

---

## 8. Repository Layer

All repositories use jOOQ for type-safe SQL queries against the SQLite database.

### IDriverRepo.java / JooqDriverRepo.java
**Location**: `src/main/java/htwsaar/nordpol/repository/driver/`

Repository for driver data persistence.

**Interface Methods**:

| Method | Description |
|--------|-------------|
| `saveOrUpdateDriverForYear()` | Insert or update driver for a specific year |
| `getDriverByFullNameForYear()` | Find driver by first/last name and year |
| `getDriverByStartNumberForYear()` | Find driver by racing number and year |
| `hasNamedDriverNumberForYear()` | Check if a driver number has name data |

**Implementation Details**:
- Uses two tables: `Drivers` and `Driver_numbers`
- Driver numbers are stored per year (can change between seasons)
- Validates all input fields before persistence
- Uses jOOQ's INSERT ... ON CONFLICT for upserts

---

### IMeetingRepo.java / JooqMeetingRepo.java
**Location**: `src/main/java/htwsaar/nordpol/repository/meeting/`

Repository for meeting/Grand Prix data.

**Interface Methods**:

| Method | Description |
|--------|-------------|
| `save()` | Insert or update a single meeting |
| `saveList()` | Insert or update multiple meetings |
| `getMeetingByYearAndLocation()` | Find meeting by year and location |
| `getMeetingsByYear()` | Get all meetings for a year |

---

### ISessionRepo.java / JooqSessionRepo.java
**Location**: `src/main/java/htwsaar/nordpol/repository/session/`

Repository for session data.

**Interface Methods**:

| Method | Description |
|--------|-------------|
| `save()` | Insert a session |
| `getSessionByMeetingKeyAndSessionName()` | Find session by meeting and name |

---

### IWeatherRepo.java / JooqWeatherRepo.java
**Location**: `src/main/java/htwsaar/nordpol/repository/weather/`

Repository for weather data (averaged per session).

**Interface Methods**:

| Method | Description |
|--------|-------------|
| `save()` | Insert averaged weather data |
| `getWeatherDataByMeetingKeyAndSessionKey()` | Get weather for a session |

---

### ILapRepo.java / JooqLapRepo.java
**Location**: `src/main/java/htwsaar/nordpol/repository/lap/`

Repository for lap timing data.

**Interface Methods**:

| Method | Description |
|--------|-------------|
| `saveAll()` | Insert multiple laps |
| `getLapsBySessionKeyAndDriverNumber()` | Get all laps for a driver in a session |
| `getFastestLapsBySessionKey()` | Get N fastest laps in a session |

**Implementation Notes**:
- Primary key: (driver_number, lap_number, session_key)
- `getFastestLapsBySessionKey()` excludes pit out laps and invalid times

---

### JooqSessionResultRepo.java
**Location**: `src/main/java/htwsaar/nordpol/repository/sessionresult/`

Repository for session results. Note: No interface defined for this repository.

**Methods**:

| Method | Description |
|--------|-------------|
| `getSessionResultBySessionKey()` | Get all results for a session |
| `saveAll()` | Insert multiple session results |

**Implementation Notes**:
- Handles qualifying data with Q1/Q2/Q3 columns
- Converts boolean flags to integers for SQLite storage
- Reconstructs list fields from individual columns

---

## 9. Service Layer

### CacheService.java
**Location**: `src/main/java/htwsaar/nordpol/service/CacheService.java`

Reusable cache orchestration logic using functional interfaces.

```java
public class CacheService {
    public <T> T getOrFetchOptional(
        Supplier<Optional<T>> dbLookup,
        Supplier<Optional<T>> apiLookup,
        Consumer<T> save,
        Supplier<? extends RuntimeException> notFound
    );

    public <T> List<T> getOrFetchList(
        Supplier<List<T>> dbLookup,
        Supplier<List<T>> apiLookup,
        Consumer<List<T>> save,
        Supplier<? extends RuntimeException> notFound
    );
}
```

**Pattern**: Database -> API -> Persist -> Exception

**Benefits**:
- Eliminates duplicated cache logic across services
- Adheres to DRY (Don't Repeat Yourself) principle
- Uses functional interfaces for flexibility

---

### DriverService.java
**Location**: `src/main/java/htwsaar/nordpol/service/driver/DriverService.java`

Service for driver-related business logic. Implements `IDriverService`.

**Key Methods**:

| Method | Description |
|--------|-------------|
| `getDriverByNameAndYear()` | Find driver by first/last name and year |
| `getDriverByNumberAndYear()` | Find driver by racing number and year |
| `getDriverByNumberAndMeetingKey()` | Find driver with specific meeting context |
| `getDriverByNumberWithFallback()` | Tries multiple strategies to find a driver |
| `preloadMissingDriversForMeeting()` | Batch load driver data for report generation |

**Validation**:
- Minimum year: 2023 (OpenF1 data availability)
- Throws `IllegalArgumentException` for invalid years

---

### MeetingService.java
**Location**: `src/main/java/htwsaar/nordpol/service/meeting/MeetingService.java`

Service for meeting data. Implements `IMeetingService`.

**Key Methods**:

| Method | Description |
|--------|-------------|
| `getMeetingByYearAndLocation()` | Find specific meeting |
| `getMeetingsForSessionReport()` | Get all meetings for a year |

**Implementation Note**:
- `getMeetingsForSessionReport()` checks if local DB has > 10 meetings before calling API (optimization)

---

### SessionService.java
**Location**: `src/main/java/htwsaar/nordpol/service/session/SessionService.java`

Service for session data. Implements `ISessionService`.

**Key Methods**:

| Method | Description |
|--------|-------------|
| `getSessionByMeetingKeyAndSessionName()` | Find session by meeting and type |

---

### WeatherService.java
**Location**: `src/main/java/htwsaar/nordpol/service/weather/WeatherService.java`

Service for weather data with averaging logic. Implements `IWeatherService`.

**Key Methods**:

| Method | Description |
|--------|-------------|
| `getWeatherByLocationYearAndSessionName()` | Get weather with full context |
| `getWeatherByMeetingAndSessionKey()` | Get weather by keys |

**Special Feature**: `calculateAverageData()`
- Aggregates multiple weather readings into single averaged values
- Determines rainfall: true if ANY reading had rain

---

### LapService.java
**Location**: `src/main/java/htwsaar/nordpol/service/lap/LapService.java`

Service for lap timing data. Implements `ILapService`.

**Key Methods**:

| Method | Description |
|--------|-------------|
| `getLapsByLocationYearSessionNameAndDriverNumber()` | Get all laps with context |
| `getLapsBySessionKeyAndDriverNumber()` | Get raw lap data |
| `getFastestLapByLocationYearAndSessionName()` | Get N fastest laps in session |
| `getFastestLapByLocationYearSessionNameAndDriverNumber()` | Get N fastest laps for a driver |

**Fastest Lap Filtering**:
- Excludes laps with duration <= 0
- Excludes pit out laps
- Sorts by lap duration ascending
- Limits to requested count

---

### SessionResultService.java
**Location**: `src/main/java/htwsaar/nordpol/service/sessionResult/SessionResultService.java`

Service for session results.

**Key Methods**:

| Method | Description |
|--------|-------------|
| `getResultByLocationYearAndSessionType()` | Get sorted session results |

**Result Sorting**:
1. DNF/DNS/DSQ drivers pushed to bottom
2. Sort by position (0 treated as last)
3. Tie-breaker: driver number

---

### SessionReportService.java
**Location**: `src/main/java/htwsaar/nordpol/service/report/SessionReportService.java`

Orchestrates data gathering for PDF report generation.

**Key Method**: `buildReport(location, year, sessionName, topDrivers)`

**Process**:
1. Fetch meeting and session data
2. Fetch weather data
3. Fetch session results
4. Filter to top N drivers (if specified)
5. Preload missing driver data
6. Fetch lap data for each driver
7. Assemble `SessionReport` object

**Error Handling**:
- Creates "Unknown Driver" placeholder if driver lookup fails
- Returns empty list if lap lookup fails

---

## 10. CLI Layer

### F1CLI.java
**Location**: `src/main/java/htwsaar/nordpol/cli/F1CLI.java`

Root command that registers all subcommands.

```java
@Command(name = "f1-insight",
        mixinStandardHelpOptions = true,
        subcommands = {
            DriverCommand.class,
            WeatherCommand.class,
            FastestLapCommand.class,
            LapCommand.class,
            SessionReportCommand.class
        }
)
public class F1CLI { }
```

---

### DriverCommand.java
**Location**: `src/main/java/htwsaar/nordpol/cli/DriverCommand.java`

Command to display driver information.

**Usage**: `f1-insight driver-info -fn <firstName> -ln <lastName> [-y <year>]`

**Options**:

| Option | Required | Default | Description |
|--------|----------|---------|-------------|
| `--first-name`, `-fn` | Yes | - | Driver's first name |
| `--last-name`, `-ln` | Yes | - | Driver's last name |
| `--year`, `-y` | No | Current year | Season year |

---

### WeatherCommand.java
**Location**: `src/main/java/htwsaar/nordpol/cli/WeatherCommand.java`

Command to display weather information.

**Usage**: `f1-insight weather-info -l <location> -sn <session> [-y <year>]`

**Options**:

| Option | Required | Default | Description |
|--------|----------|---------|-------------|
| `--location`, `-l` | Yes | - | Race location (e.g., "Monza") |
| `--session-name`, `-sn` | Yes | - | Session type (FP1, Quali, Race, etc.) |
| `--year`, `-y` | No | Current year | Season year |

---

### LapCommand.java
**Location**: `src/main/java/htwsaar/nordpol/cli/LapCommand.java`

Command to display all laps for a driver.

**Usage**: `f1-insight lap-info -l <location> -sn <session> -d <driverNumber> [-y <year>]`

**Options**:

| Option | Required | Default | Description |
|--------|----------|---------|-------------|
| `--location`, `-l` | Yes | - | Race location |
| `--session-name`, `-sn` | Yes | - | Session type |
| `--driver-number`, `-d` | Yes | - | Driver's racing number |
| `--year`, `-y` | No | Current year | Season year |

---

### FastestLapCommand.java
**Location**: `src/main/java/htwsaar/nordpol/cli/FastestLapCommand.java`

Command to display fastest lap(s) in a session.

**Usage**: `f1-insight fastest-lap -l <location> -sn <session> [-y <year>] [-dn <driver>] [-tl <count>]`

**Options**:

| Option | Required | Default | Description |
|--------|----------|---------|-------------|
| `--location`, `-l` | Yes | - | Race location |
| `--session-name`, `-sn` | Yes | - | Session type |
| `--year`, `-y` | No | Current year | Season year |
| `--driver-number`, `-dn` | No | - | Filter to specific driver |
| `--top-laps`, `-tl` | No | 1 | Number of fastest laps to show |

---

### SessionReportCommand.java
**Location**: `src/main/java/htwsaar/nordpol/cli/SessionReportCommand.java`

Command to generate a PDF session report.

**Usage**: `f1-insight session-report -l <location> -sn <session> [-y <year>] [-td <count>] [-o <path>]`

**Options**:

| Option | Required | Default | Description |
|--------|----------|---------|-------------|
| `--location`, `-l` | Yes | - | Race location |
| `--session-name`, `-sn` | Yes | - | Session type |
| `--year`, `-y` | No | Current year | Season year |
| `--top-drivers`, `-td` | No | All | Limit to top N drivers |
| `--output`, `-o` | No | `reports/session-report-*.pdf` | Output file path |

**Output**:
- PDF report with weather summary, results table, and lap time chart
- Default location: `reports/` directory

---

### SessionNameConverter.java
**Location**: `src/main/java/htwsaar/nordpol/cli/converter/SessionNameConverter.java`

PicoCLI type converter for `SessionName` enum.

```java
public class SessionNameConverter implements CommandLine.ITypeConverter<SessionName> {
    @Override
    public SessionName convert(String value) {
        return SessionName.fromString(value);
    }
}
```

---

### View Classes

Located in `src/main/java/htwsaar/nordpol/cli/view/`, these records bundle domain data with contextual information for display.

#### WeatherWithContext.java
```java
public record WeatherWithContext(
    String meetingName,
    String countryName,
    SessionName sessionName,
    Weather weather
) {}
```

#### LapsWithContext.java
```java
public record LapsWithContext(
    String meetingName,
    String driverName,
    SessionName sessionName,
    List<Lap> laps
) {}
```

#### FastestLapsWithContext.java
```java
public record FastestLapsWithContext(
    String meetingName,
    SessionName sessionName,
    List<Driver> drivers,
    List<Lap> fastestLaps
) {}
```

#### SessionResultWithContext.java
```java
public record SessionResultWithContext(
    String meetingName,
    SessionName sessionName,
    List<SessionResult> results
) {}
```

---

## 11. Utility Classes

### Formatter.java
**Location**: `src/main/java/htwsaar/nordpol/util/Formatter.java`

Formats domain objects for CLI output with ANSI styling.

**Methods**:

| Method | Description |
|--------|-------------|
| `formatDriver()` | Format driver info with bold header |
| `formatWeather()` | Format weather data with units |
| `formatLaps()` | Format lap table with sector times |
| `formatFastestLap()` | Format single fastest lap |
| `formatFastestLaps()` | Format multiple fastest laps table |
| `formatSessionResults()` | Format results table (race or qualifying) |

**Features**:
- ANSI bold text for headers (`\u001B[1m`)
- Automatic detection of qualifying vs race format
- Handles DNF/DNS/DSQ status display

---

### Mapper.java
**Location**: `src/main/java/htwsaar/nordpol/util/Mapper.java`

Converts DTOs to domain objects.

**Methods**:

| Method | Input | Output |
|--------|-------|--------|
| `toDriver()` | DriverDto | Driver |
| `toMeeting()` | MeetingDto | Meeting |
| `toSession()` | SessionDto | Session |
| `toWeather()` | WeatherDto | Weather |
| `toLap()` | LapDto | Lap |
| `toSessionResult()` | SessionResultDto | SessionResult |

**Notable Transformations**:
- `toSession()`: Parses session name string to `SessionName` enum
- `toWeather()`: Converts rainfall int (0/1) to boolean
- `toSessionResult()`: Normalizes null lists to empty lists

---

### SessionReportRenderer.java
**Location**: `src/main/java/htwsaar/nordpol/util/SessionReportRenderer.java`

Generates PDF reports using Apache PDFBox and XChart.

**Main Method**: `render(SessionReport report, Path outputPath)`

**PDF Contents**:
1. **Header**: Meeting name, session type, year, location
2. **Weather Summary**: Air/track temperature, humidity, wind, rainfall
3. **Results Table**: Position, driver name, number, gaps/times
4. **Lap Time Chart**: XY chart comparing lap times across drivers

**Implementation Details**:
- Page size: US Letter
- Fonts: Helvetica (regular, bold), Courier (tables)
- Chart dimensions: 900x420 pixels
- Handles page overflow for chart placement

---

## 12. Exception Classes

All exceptions extend `RuntimeException` for unchecked exception handling.

### DriverNotFoundException.java
**Location**: `src/main/java/htwsaar/nordpol/exception/`

```java
public class DriverNotFoundException extends RuntimeException {
    public DriverNotFoundException(String firstName, String lastName, int year);
    public DriverNotFoundException(int number, int year);
}
```

### MeetingNotFoundException.java
```java
public class MeetingNotFoundException extends RuntimeException {
    public MeetingNotFoundException(int year, String location);
}
```

### SessionNotFoundException.java
```java
public class SessionNotFoundException extends RuntimeException {
    public SessionNotFoundException(int meetingKey, String sessionName);
}
```

### WeatherNotFoundException.java
```java
public class WeatherNotFoundException extends RuntimeException {
    public WeatherNotFoundException(int meetingKey, int sessionKey);
}
```

### LapNotFoundException.java
```java
public class LapNotFoundException extends RuntimeException {
    public LapNotFoundException(int sessionKey, int driverNumber);
    public LapNotFoundException(int sessionKey);
}
```

---

## 13. Database Schema

**File**: `src/main/resources/schema.sql`

### Tables

#### Meetings
```sql
CREATE TABLE "Meetings" (
    meeting_key INTEGER NOT NULL PRIMARY KEY,
    country_name TEXT NOT NULL,
    country_code TEXT NOT NULL,
    location TEXT NOT NULL,
    meeting_name TEXT NOT NULL,
    "year" INTEGER NOT NULL
);
```

#### Sessions
```sql
CREATE TABLE "Sessions" (
    session_key INTEGER NOT NULL PRIMARY KEY,
    meeting_key INTEGER NOT NULL REFERENCES "Meetings"(meeting_key),
    session_name TEXT NOT NULL,
    session_type TEXT NOT NULL
);
```

#### Drivers
```sql
CREATE TABLE "Drivers" (
    driver_id INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
    first_name TEXT NOT NULL,
    last_name TEXT NOT NULL,
    team_name TEXT NOT NULL
);
```

#### Driver_numbers
```sql
CREATE TABLE "Driver_numbers" (
    id INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
    driver_id INTEGER NOT NULL REFERENCES "Drivers"(driver_id),
    start_number INTEGER NOT NULL,
    "year" INTEGER NOT NULL,
    meeting_key INTEGER
);
```

#### Laps
```sql
CREATE TABLE "Laps" (
    driver_number INTEGER NOT NULL,
    lap_number INTEGER NOT NULL,
    session_key INTEGER NOT NULL REFERENCES "Sessions"(session_key),
    duration_sector_1 DOUBLE NOT NULL,
    duration_sector_2 DOUBLE NOT NULL,
    duration_sector_3 DOUBLE NOT NULL,
    lap_duration DOUBLE NOT NULL,
    is_pit_out_lap INTEGER NOT NULL,
    PRIMARY KEY (driver_number, lap_number, session_key)
);
```

#### Weather
```sql
CREATE TABLE "Weather" (
    session_key INTEGER NOT NULL REFERENCES "Sessions"(session_key),
    meeting_key INTEGER NOT NULL REFERENCES "Meetings"(meeting_key),
    avg_air_temperature DOUBLE NOT NULL,
    avg_humidity DOUBLE NOT NULL,
    is_rainfall INTEGER NOT NULL,
    avg_track_temperature DOUBLE NOT NULL,
    avg_wind_direction DOUBLE NOT NULL,
    avg_wind_speed DOUBLE NOT NULL,
    PRIMARY KEY (session_key, meeting_key)
);
```

#### session_results
```sql
CREATE TABLE session_results (
    session_key INTEGER NOT NULL,
    driver_number INTEGER NOT NULL,
    position INTEGER,
    dnf INTEGER NOT NULL,
    dns INTEGER NOT NULL,
    dsq INTEGER NOT NULL,
    gap_to_leader_q1 TEXT,
    gap_to_leader_q2 TEXT,
    gap_to_leader_q3 TEXT,
    duration_q1 REAL,
    duration_q2 REAL,
    duration_q3 REAL,
    PRIMARY KEY (session_key, driver_number)
);
```

### Entity Relationship Diagram

```
+-------------+       +-------------+       +--------+
|  Meetings   |1-----*|  Sessions   |1-----*|  Laps  |
+-------------+       +-------------+       +--------+
      |                     |
      |                     |
      +----------+----------+
                 |
                 v
            +---------+
            | Weather |
            +---------+

+----------+       +----------------+
| Drivers  |1-----*| Driver_numbers |
+----------+       +----------------+

+-------------+       +-----------------+
|  Sessions   |1-----*| session_results |
+-------------+       +-----------------+
```

---

## 14. Dependencies

### Runtime Dependencies

| Dependency | Version | Purpose |
|------------|---------|---------|
| jackson-databind | 2.17.1 | JSON serialization/deserialization |
| sqlite-jdbc | 3.45.1.0 | SQLite database driver |
| jooq | 3.19.7 | Type-safe SQL queries |
| picocli | 4.7.7 | CLI framework |
| okhttp | 5.2.0 | HTTP client |
| slf4j-simple | 1.7.36 | Logging |
| xchart | 3.8.7 | Chart generation |
| pdfbox | 2.0.30 | PDF generation |

### Test Dependencies

| Dependency | Version | Purpose |
|------------|---------|---------|
| junit-jupiter | 5.14.1 | Unit testing framework |
| mockito-core | 5.18.0 | Mocking framework |
| mockito-junit-jupiter | 5.18.0 | Mockito JUnit 5 integration |
| assertj-core | 3.27.6 | Fluent assertions |
| mockwebserver | 5.2.0 | HTTP mock server |

### Build Plugins

| Plugin | Purpose |
|--------|---------|
| jooq-codegen-maven | Generate jOOQ classes from schema.sql |
| exec-maven-plugin | Run database initialization |
| maven-shade-plugin | Create executable fat JAR |

---

## Class Summary

| Category | Count |
|----------|-------|
| Configuration | 3 |
| Domain (records) | 8 |
| API Clients | 6 |
| DTOs | 6 |
| Repositories | 6 |
| Repository Interfaces | 5 |
| Services | 8 |
| Service Interfaces | 5 |
| CLI Commands | 6 |
| View Classes | 4 |
| Utilities | 3 |
| Exceptions | 5 |
| **Total** | **65** |

---

*Documentation generated for F1 Insight Tool v1.0-SNAPSHOT*
