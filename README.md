Thanks to Miresker (https://github.com/Miresker/CurseforgeZipDownloader) its the one who made this i just fix some bug and i full scan if this has malware or virus or backdoor <img width="128" height="43" alt="image" src="https://github.com/user-attachments/assets/09f92143-5db7-45c3-a61b-51fa48e42d33" /> to the end all false call all safe :3



# CurseforgeZipDownloader

A .NET 10.0 open-source tool that extracts CurseForge modpack `.zip` files and downloads the listed mod `.jar` files from the official CurseForge API, so you can use them in an external launcher.

Licensed under GNU AGPLv3.

---

## What it does

1. Finds a `.zip` file (CurseForge modpack) in the current directory
2. Extracts the zip to a subfolder
3. Reads `manifest.json` from the extracted folder
4. Builds CurseForge API URLs from each mod entry in the manifest
5. Downloads mod files from `https://www.curseforge.com/api/v1/mods/{projectID}/files/{fileID}`
6. Saves downloaded `.jar` mods into a `mods` folder
7. Moves non-`.jar` files (texturepacks, datapacks, config files) into an `additional_files` subfolder

---

## Key features (modified version)

- **Skip-on-error:** If a mod returns HTTP 404 (deleted/removed) or any other error, the program skips it and continues downloading the remaining mods instead of stopping.
- **Download summary:** At the end, it prints a summary showing total mods attempted, successfully downloaded, and failed — including each failed mod's index, name, and URL.
- **Log file:** All console output is written to `CurseforgeZipDownloader.log` in the current directory.
- **Custom icon:** The executable uses `fargonedodalonging.ico`.
- **No hardcoded C2, no keylogging, no registry persistence, no process injection** — verified via static source code review.

---

## How to use

### Option 1: Run from source

1. Install the [.NET 10.0 SDK](https://dotnet.microsoft.com/download).
2. Open a terminal in the project folder:
   ```cmd
   cd C:\Users\MACBOOK\Downloads\sss\extracted_source\CurseforgeZipDownloader-master\CurseforgeZipDownloader
   ```
3. Build:
   ```cmd
   dotnet build -c Release --source https://api.nuget.org/v3/index.json
   ```
4. Run:
   ```cmd
   dotnet run -c Release --source https://api.nuget.org/v3/index.json
   ```
5. Place a CurseForge modpack `.zip` in the same folder and run the program again.

### Option 2: Publish a standalone exe (runs without .NET SDK)

```cmd
dotnet publish -c Release -r win-x64 --self-contained -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true --source https://api.nuget.org/v3/index.json -o ..\..\..\normal
```

This produces a single `[CurseforgeZipDownloader.exe](https://github.com/SAIBORC/CurseforgeZipDownloader_FIX_editon/releases/download/last_update/CurseforgeZipDownloader.exe)` (~75 MB) that runs on any Windows 10/11 64-bit machine without installing anything.

---

## How to build

### Prerequisites
- [.NET 10.0 SDK](https://dotnet.microsoft.com/download)
- Internet access (to restore the `Newtonsoft.Json` NuGet package)

### Steps

```cmd
# Navigate to the project folder
cd C:\Users\MACBOOK\Downloads\sss\extracted_source\CurseforgeZipDownloader-master\CurseforgeZipDownloader

# Restore packages and build
dotnet build -c Release --source https://api.nuget.org/v3/index.json

# Or publish a self-contained single-file exe
dotnet publish -c Release -r win-x64 --self-contained -p:PublishSingleFile=true --source https://api.nuget.org/v3/index.json -o <output-folder>
```

### Output folders
- Build: `bin\Release\net10.0\`
- Publish: specified `-o` folder (contains `CurseforgeZipDownloader.exe` + required runtime DLLs unless single-file)

---

## Project structure

```
CurseforgeZipDownloader-master/
├── CurseforgeZipDownloader/
│   ├── Program.cs              # Main application logic (download, extract, log, summary)
│   ├── Manifest.cs             # Data models for manifest.json deserialization
│   ├── CurseforgeZipDownloader.csproj  # Project file (.NET 10.0, Newtonsoft.Json)
│   └── CurseforgeZipDownloader.sln     # Solution file
├── fargonedodalonging.ico      # Application icon
├── LICENSE.txt                 # GNU AGPLv3 license
├── README.md                   # This file
└── .gitattributes
```

---

## Capabilities & limitations

**Capabilities:**
- Extracts CurseForge modpack `.zip` files
- Downloads `.jar` mod files from the official CurseForge API
- Organizes non-mod files into `additional_files/`
- Skips failed/deleted mods (HTTP 404, network errors) without stopping
- Generates a download summary and log file

**Limitations:**
- Does **not** scan downloaded mods or modpack zips for malware — use only modpacks from trusted sources
- Requires internet access to contact CurseForge API
- Only handles `.zip` modpacks (one at a time)
- Written for Windows (.NET 10.0)

---

## Security note

The source code was statically reviewed line-by-line. It contains:
- No obfuscation, no packing, no anti-VM/anti-debug
- No keylogging, credential theft, or password harvesting
- No registry persistence, Run keys, or scheduled tasks
- No process injection, reverse shell, bind shell, or C2 communication
- No hardcoded IP addresses or malicious domains
- Network activity is limited to `curseforge.com/api/v1/`

The executable was never executed during analysis — all checks were static only.

---

## License

GNU Affero General Public License v3.0. See `LICENSE.txt` for details.
