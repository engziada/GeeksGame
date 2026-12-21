# AGENTS.md

## What this is
The first attempt at the Geeks' Game: a WPF app where faces are dragged into country boxes. A solution wrapper around one project, `GeeksGame`, and the least complete of the three. Superseded by `engziada/GeeksGame_Dekstop` and then `engziada/GeeksGameFinal`. Untouched since 2020-10-29.

## Stack
C# on .NET Framework 4.8, WPF, non-SDK-style project (`ToolsVersion="15.0"`). Only the four box images (`ChineseBox.png`, `JapaneseBox.png`, `KoreanBox.png`, `ThaiBox.png`) are committed; the face images live in the later copies.

## Entry points
`GeeksGame.sln` → `GeeksGame/GeeksGame.csproj` → `App.xaml`, `MainWindow.xaml` and `MainWindow.xaml.cs`.

## Run
Open `GeeksGame.sln` in Visual Studio 2022 and run. No command-line build was verified.

## Test
None.

## Deploy
None.

## Conventions
- Do not add features here. `engziada/GeeksGameFinal` is the maintained copy of this game.
- Leave the solution and project names alone; other copies reference them.

## Current state
Two commits, both 2020-10-29. It is an unfinished first pass: the drag logic is there, the asset set is incomplete. Nothing since.

## Pointers
`GeeksGame/MainWindow.xaml.cs`, `GeeksGame.sln`.
