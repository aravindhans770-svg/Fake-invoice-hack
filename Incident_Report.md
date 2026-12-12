# Incident Report — The Fake Invoice Hack

**Student name:** ____________________  
**Class / department:** ____________________  
**Date:** ____________________

## 1. Aim
To understand how fake invoice messages and phishing pages can trick users, and to learn basic prevention methods.

## 2. Tools required
- Windows / macOS / Linux computer
- Web browser
- Built-in command line

## 3. Procedure
1. Open `web/Invoice_Awareness_Demo.html` in a browser.
2. Inspect the sample invoice email and list its warning signs.
3. Review the training login form. Do not enter real credentials.
4. Run the safe network-inspection commands from the README.
5. Complete the analysis questions below.
6. Save screenshots in the `evidence` folder.

## 4. Observations
- The sample message uses urgency and a generic greeting.
- The sender address is unfamiliar and should be verified.
- The training login form does not submit or store passwords.
- Network commands can show configuration and listening ports.

## 5. Analysis questions and answers

### Q1. How did the hacker trick the user into running malware?
A fake invoice may be disguised as an ordinary document and sent with a message that creates urgency. A user may open it without checking the real file type or sender.

### Q2. If a hacker steals a password, what could they do with it?
They may try to access the victim's email or other accounts, view private information, impersonate the victim, or attempt password reuse on other services.

### Q3. How can a user protect against a fake extension?
Enable file-name extensions, check the full file name and type, avoid unexpected attachments, and confirm suspicious files with the sender through a trusted channel.

### Q4. How can a user protect against a phishing page?
Check the domain carefully, avoid links in unexpected messages, use a password manager and MFA, and report suspicious pages. Never enter credentials on an untrusted site.

## 6. Evidence checklist
- [ ] Screenshot of the sample invoice awareness page
- [ ] Screenshot of the phishing-awareness training form
- [ ] Screenshot of the safe simulation result
- [ ] Screenshot of safe command-line output

## 7. Conclusion
This project demonstrates common social-engineering warning signs and basic defensive practices. It shows why users should verify attachments and websites, protect passwords, and report suspicious activity.

**Safety note:** This project is a harmless simulation. It does not create malware, hide extensions, collect passwords, or access saved Wi-Fi passwords or clipboard contents.
