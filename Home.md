# Gomon

## Overview

**Gomon** is a command-line tool designed to automatically restart your Go application whenever file changes are detected. It leverages the [Cobra](https://github.com/spf13/cobra) library for command-line interface management and [fsnotify](https://github.com/fsnotify/fsnotify) for monitoring file system changes. Gomon can also be integrated with Docker to manage application restarts in a containerized environment.

## Installation

To get started with Gomon, clone the repository and build the project:

```bash
git clone https://github.com/yourusername/gomon.git
cd gomon
go build -o gomon
```

## Usage

Gomon provides two primary commands: `start` and `stop`.

### Commands

- **`gomon start`**
  - Starts the file watcher for your Go application.
  - **Flags:**
    - `--app, -a`: Path to the Go application to run (required).
    - `--debounce, -d`: Debounce duration for file changes (default: 1 second).
    - `--docker`: Use Docker for restarting the app.

  ```bash
  gomon start --app /path/to/your/app.go
  ```

- **`gomon stop`**
  - Stops the file watcher.

  ```bash
  gomon stop
  ```

### Example

To start watching a Go application located at `./myapp/main.go`, run:

```bash
gomon start --app ./myapp/main.go
```

To stop the watcher, use:

```bash
gomon stop
```

## How It Works

1. **File Monitoring**: Gomon uses `fsnotify` to watch for file changes in the specified application directory. It ignores certain directories like `.git`, `vendor`, `node_modules`, and `output` by default.

2. **Debouncing**: When a file change is detected, Gomon waits for a specified debounce duration before triggering a restart. This prevents multiple rapid restarts when several files are changed in quick succession.

3. **Building the Application**: When changes are detected, Gomon automatically builds the Go application and runs the resulting binary.

4. **Docker Integration**: If Gomon detects that it's running inside a Docker environment, it will execute `docker-compose up -d` to manage the application's lifecycle.

5. **Manual Restart**: Users can manually restart the application by typing `rs` in the terminal while Gomon is running.

## Contributing

Contributions are welcome! Please submit a pull request or open an issue to discuss changes.

## License

This project is licensed under the MIT License.
