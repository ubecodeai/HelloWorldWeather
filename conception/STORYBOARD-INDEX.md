# Storyboard Index: HelloWorldWeather

## Metadata
- **Workspace**: HelloWorldWeather
- **Generated**: 12/30/2025, 12:50:33 PM
- **Total Cards**: 10
- **Total Connections**: 9

## Complete Flow Diagram

```mermaid
flowchart TD
    card1765943031022["○ display prompt results"]
    card1765937186735["○ display weather data on screen"]
    card1766171921085["○ Enter City"]
    card1765937824816["○ Environment"]
    card1766171779671["○ Navigation"]
    card1765940802459["○ Provide Prompt field"]
    card1765937126217["○ pull weather data"]
    card1765937281984["○ read default location"]
    card1765942941837["○ send prompt data to openweather API"]
    card1765937081415["○ start app"]
    card1765937281984 --> card1765937824816
    card1765937824816 --> card1765937081415
    card1765937081415 --> card1765937186735
    card1765937186735 --> card1765937126217
    card1765937126217 --> card1766171779671
    card1766171779671 --> card1765940802459
    card1765940802459 --> card1766171921085
    card1766171921085 --> card1765942941837
    card1765942941837 --> card1765943031022
```

## Story Cards

| # | Title | Lifecycle | X | Y | File | Dependencies |
|---|-------|-----------|---|---|------|-------------|
| 1 | [display prompt results](./STORY-DISPLAY-PROMPT-RESULTS.md) | Draft | 1345 | 1102 | STORY-DISPLAY-PROMPT-RESULTS.md | 1 |
| 2 | [display weather data on screen](./STORY-DISPLAY-WEATHER-DATA-ON-SCREEN.md) | Draft | 433 | 283 | STORY-DISPLAY-WEATHER-DATA-ON-SCREEN.md | 2 |
| 3 | [Enter City](./STORY-ENTER-CITY.md) | Draft | 515 | 1041 | STORY-ENTER-CITY.md | 2 |
| 4 | [Environment](./STORY-ENVIRONMENT.md) | Draft | 535 | 57 | STORY-ENVIRONMENT.md | 2 |
| 5 | [Navigation](./STORY-NAVIGATION.md) | Draft | 514 | 556 | STORY-NAVIGATION.md | 2 |
| 6 | [Provide Prompt field](./STORY-PROVIDE-PROMPT-FIELD.md) | Draft | 515 | 830 | STORY-PROVIDE-PROMPT-FIELD.md | 2 |
| 7 | [pull weather data](./STORY-PULL-WEATHER-DATA.md) | Draft | 958 | 288 | STORY-PULL-WEATHER-DATA.md | 2 |
| 8 | [read default location](./STORY-READ-DEFAULT-LOCATION.md) | Draft | 105 | 47 | STORY-READ-DEFAULT-LOCATION.md | 1 |
| 9 | [send prompt data to openweather API](./STORY-SEND-PROMPT-DATA-TO-OPENWEATHER-API.md) | Draft | 956 | 1101 | STORY-SEND-PROMPT-DATA-TO-OPENWEATHER-API.md | 2 |
| 10 | [start app](./STORY-START-APP.md) | Draft | 949 | 65 | STORY-START-APP.md | 2 |

## Connections Data

| Connection ID | From Card ID | To Card ID |
|---------------|--------------|------------|
| conn-card-1765937281984-card-1765937824816-1767110293271 | card-1765937281984 | card-1765937824816 |
| conn-card-1765937824816-card-1765937081415-1767110295487 | card-1765937824816 | card-1765937081415 |
| conn-card-1765937081415-card-1765937186735-1767110342071 | card-1765937081415 | card-1765937186735 |
| conn-card-1765937186735-card-1765937126217-1767110347104 | card-1765937186735 | card-1765937126217 |
| conn-card-1765937126217-card-1766171779671-1767110365138 | card-1765937126217 | card-1766171779671 |
| conn-card-1766171779671-card-1765940802459-1767110368670 | card-1766171779671 | card-1765940802459 |
| conn-card-1765940802459-card-1766171921085-1767110370388 | card-1765940802459 | card-1766171921085 |
| conn-card-1766171921085-card-1765942941837-1767110372187 | card-1766171921085 | card-1765942941837 |
| conn-card-1765942941837-card-1765943031022-1767127831986 | card-1765942941837 | card-1765943031022 |

## Card Positions Data

| Card ID | Title | X | Y |
|---------|-------|---|---|
| card-1765943031022 | display prompt results | 1345 | 1102 |
| card-1765937186735 | display weather data on screen | 433 | 283 |
| card-1766171921085 | Enter City | 515 | 1041 |
| card-1765937824816 | Environment | 535 | 57 |
| card-1766171779671 | Navigation | 514 | 556 |
| card-1765940802459 | Provide Prompt field | 515 | 830 |
| card-1765937126217 | pull weather data | 958 | 288 |
| card-1765937281984 | read default location | 105 | 47 |
| card-1765942941837 | send prompt data to openweather API | 956 | 1101 |
| card-1765937081415 | start app | 949 | 65 |
