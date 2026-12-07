# Aika Last Journey

Early C# server skeleton for the MMORPG **Aika Online**, with a game server
(.NET Core 2.0) and a web server (.NET Framework 4.7.1).

## Layout

- `Game Server/Aika_Game_Server/` - game server (`Program.cs`, `ServerSocket.cs`, `Load.cs`)
- `Game Server/Aika_Game_Server.sln` - solution
- `Web Server/Aika_Web_Server/` - web server skeleton
- `Web Server/Aika_Web_Server.sln` - solution

## Build

```powershell
dotnet build "Game Server/Aika_Game_Server.sln"
```

The web server targets .NET Framework 4.7.1 and builds with Visual Studio.

## Status

Incomplete skeleton: the web server runs an empty loop and the game server only
reads its configuration. Published for archival purposes.

## License

No license was declared by the original authors; this copy is redistributed
for reference only. See [NOTICE.md](NOTICE.md).
