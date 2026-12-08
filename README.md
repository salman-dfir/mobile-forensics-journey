# Mobile Digital Forensics Journey — Salman Nafees Khan

## Level 1: Evidence Preservation & Lock States

### Topic 1: Volatile vs. Non-Volatile Data & BFU/AFU States
- **Volatile Data (RAM):** Temporary memory. If a phone restarts or the battery hits 0%, RAM is wiped permanently—losing live network IPs, running spyware processes, and decryption keys.
- **Non-Volatile Data (Storage):** Permanent memory (photos, chats, APKs), but encrypted until unlocked.
- **BFU (Before First Unlock):** Phone just restarted; PIN not entered yet. Decryption keys are locked in hardware—almost no data can be extracted.
- **AFU (After First Unlock):** Phone unlocked at least once after boot. Decryption keys stay loaded in RAM, allowing forensic extraction.
- **First-Responder Rule:** Check lock state -> Plug in charger immediately -> Turn ON Airplane Mode -> Never reboot the phone.
