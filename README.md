# The Fake Invoice Hack — Safe Awareness Simulation

## Project overview
This beginner-friendly project demonstrates the ideas behind a fake-invoice phishing and malware attack **without creating malware, hiding file extensions, collecting passwords, or accessing private clipboard/Wi-Fi data**.

### Learning objectives
- Recognize suspicious invoice attachments and misleading file names.
- Understand how phishing pages imitate legitimate login pages.
- Learn why passwords must never be entered on untrusted pages.
- Inspect basic network information using safe commands.
- Document findings and explain prevention.

## Requirements
- Windows, macOS, or Linux computer
- A modern web browser
- No external software or internet connection required

## Run the demonstration
1. Extract the ZIP file.
2. Open `web/Invoice_Awareness_Demo.html` in a browser.
3. Read the sample invoice message and inspect the warning signs.
4. Scroll to the training login example. **Do not enter a real password.** The form intentionally does not submit, save, or transmit anything.
5. Click **Show safe simulation result** to see a local training message.
6. Complete `Incident_Report.md` and add your own screenshots to the `evidence` folder.

## Safe command-line practice
Windows PowerShell:
```powershell
Get-Date
Get-NetIPConfiguration
Get-NetTCPConnection -State Listen
```

Windows CMD:
```cmd
ipconfig
netstat -ano
```

macOS Terminal:
```bash
date
ifconfig
netstat -an
```

These commands show date, network configuration, or connection/listening-port information. Do not run commands that reveal saved Wi-Fi passwords or private clipboard contents on shared or untrusted systems.

## Project phases
1. **Attack awareness:** inspect the sample invoice and identify social-engineering clues.
2. **Command line:** inspect basic network information safely.
3. **Defender:** close the demo and remove the extracted project folder when finished.
4. **Incident report:** answer the questions and attach screenshots.

## Important
This is an educational simulation only. It does not create or execute malware, disguise file extensions, capture credentials, or send data anywhere.
