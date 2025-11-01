# Module 2 – Forensic Copy & Hash Verification

## Purpose
The purpose of this project is to create a forensic copy of digital evidence, verify its integrity using SHA256 hashes, and demonstrate how tampering can be detected.

## Tools Used
- Windows 10/11
- PowerShell in VS Code
- GitHub for version control

## Process Summary

### 1. Created Evidence Folder
I created a folder named `evidence` and placed five sample evidence files inside it.

### 2. Generated SHA256 Hashes for Original Evidence
I calculated the hash values and stored them in a separate folder named `evidence-hashes`.

### 3. Created a Forensic Working Copy
I used PowerShell to copy the `evidence` folder into `evidence-copy`.

### 4. Generated SHA256 Hashes for the Working Copy
Hashes for the copied files were saved in a folder named `evidence-copy-hashes`.

### 5. Verified Integrity
I compared the hash files and confirmed they matched.

### Hash Comparison Table
| File Name | Original SHA256 Hash | Copy SHA256 Hash | Match? |
|----------|----------------------|------------------|--------|
| file1.txt | (paste hash) | (paste hash) | ✅ Match |
| file2.txt | (paste hash) | (paste hash) | ✅ Match |
| file3.txt | (paste hash) | (paste hash) | ✅ Match |
| file4.txt | (paste hash) | (paste hash) | ✅ Match |
| file5.txt | (paste hash) | (paste hash) | ✅ Match |

### 6. Demonstrated Tampering Detection
I modified one file in the working copy and recalculated its hash. The hash changed, confirming that even small edits are detectable.

## Conclusion
This process ensures that the original evidence is preserved while allowing analysis to occur safely on a verified copy. Any tampering will be detected using hashing techniques.
