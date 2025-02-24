# Download, Build & Installation

## Anforderungen

Für dieses Projekt wird das Buildtool CMake in der Version 3.30 oder höher benötigt, ebenso wie die C Version 23, da eingie, mit dieser Version neu eingefügte Features, verwendet werden.

## Download

Bevor das Projekt compiled werden kann, muss der Code gedownloaded werden. Hierfür gibt es mehrere Möglichkeiten:

- git clone
    - `git clone https://github.com/Julessh05-Studium/routing-algorithm`
- download source code
    - der source code kann in der Weboberfläche des [Repositories](https://github.com/Julessh05-Studium/routing-algorithm) heruntergeladen werden.
- weitere Informationen zum clonen gibt es in der [Github Doku](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)

## CMake

Nachdem das Projekt gecloned wurde, muss cmake im entsprechenden Verzeichnis ausfgeführt werden, damit die benötigten build files erstellt werden können, und das Projekt letzten Endes kompiliert werden kann. Nachfolgend werden die benötigten Schritte hierfür erklärt.

### Build

Um das Projekt zu bauen wird `cmake .` im Verzeichnis ausgeführt. Dies konfiguriert den build entsprechend, basierend auf dem Hostsystem und den installierten build tools.

Anschließend wird `cmake --build .`ausgeführt, um das projekt zu kompilieren.

### Install

Zuletzt wird noch `cmake --install .` ausgeführt, um den kompilierten Binärcode zu installieren. Je nach System, Benutzer und Verzeichnis werden hierfür Rootrechte benötigt.