# Backdoor Remote Access (RAT)

**Backdoor Remote Access (RAT)** is an educational project designed to demonstrate remote computer access concepts through reverse shell communication and Windows Service integration.

## Features

- Automatic reverse shell connection when the target becomes available.
- Persistence mechanism across system restarts.
- Windows Service integration.
- Stealth mode without a visible console window.
- Network communication using WinSock.

---

## Installation and Usage

### 1. Server Setup

1. Start **Ngrok** to establish a public TCP endpoint:

   ```sh
   ngrok tcp 4444
   ```

2. Start the server-side listener:

   ```sh
   python attacker.py
   ```

3. The server is ready to receive incoming connections.

### 2. Target Setup

1. Compile `backdoor.cpp` into an executable:

   ```sh
   g++ backdoor.cpp -o backdoor.exe -mwindows -lws2_32 -lwininet
   ```

2. Register the application as a Windows Service.

3. Verify the service configuration and execution status.

### 3. Session Management

The server-side interface provides session management capabilities, including listing active connections and interacting with authorized test environments.

---

## Removal and Cleanup

To remove the application from a test environment, ensure that its associated service and files are properly uninstalled.

---

## Disclaimer

This project is intended strictly for educational purposes, security research, and authorized penetration testing.

**Do not use this software on systems without explicit permission from their owners.** Unauthorized access to computer systems may violate applicable laws and regulations.
