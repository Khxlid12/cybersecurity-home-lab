# DF-001 | Digital Forensics File Integrity Investigation

**Investigator:** Khalid Bawa-Allah  
**Date:** December 29, 2026  
**Environment:** Kali Purple | VMware Workstation Pro  
**Investigation Type:** Simulated Digital Forensics Investigation

## 1. Objective

The purpose of this investigation was to understand digital evidence preservation, SHA-256 hashing, file integrity verification, and the detection of unauthorized file modifications through a controlled laboratory simulation.

## 2. Tools and Commands Used

- Kali Purple
- VMware Workstation Pro
- SHA-256 (`sha256sum`)
- `cp` — Working copy creation
- `cat` — File content examination
- `ls -l` — File metadata examination
- `diff -u` — File content comparison

## 3. Investigation Methodology

1. Created a structured investigation directory.
2. Generated a simulated digital evidence file.
3. Calculated and recorded the original SHA-256 hash.
4. Created a working copy and confirmed matching hashes.
5. Intentionally modified the working copy.
6. Recalculated and compared both hashes.
7. Examined file contents and modification timestamps.
8. Reverified the integrity of the original evidence.
9. Documented the investigation findings.

## 4. Key Findings

| Examination | Result |
|---|---|
| Original evidence verification | Passed |
| Initial working copy verification | Matching hashes |
| Modified working copy | SHA-256 mismatch |
| Original transaction amount | $5,000 |
| Modified transaction amount | $9,000 |
| Original file size | 31 bytes |
| Modified file size | 31 bytes |
| Final original integrity verification | Passed |

The investigation demonstrated that file contents can be modified without changing the file size. SHA-256 hashing successfully detected the difference while the original evidence retained its previously recorded hash.

## 5. Investigation Report

[View the Complete Digital Forensics Investigation Report (PDF)](DF-001-File-Integrity-Investigation.pdf)

## 6. Investigation Screenshots

### Figure 1 — Original Evidence Reverification

![Original Hash Verification](screenshots/DF-001-01-Original-Hash-Verification.png)

### Figure 2 — Working Copy Verification

![Working Copy Verification](screenshots/DF-001-02-Working-Copy-Verification.png)

### Figure 3 — Tampering Detection

![Tampering Detection](screenshots/DF-001-03-Tampering-Detection.png)

### Figure 4 — Final Investigation Verification

![Final Investigation Verification](screenshots/DF-001-04-Final-Investigation-Verification.png)

## 7. Skills Developed

- Digital evidence preservation
- Cryptographic hashing
- File integrity verification
- Linux command-line operations
- Working copy creation
- File metadata analysis
- Forensic documentation
- Detection of file modifications

## 8. Limitations

This investigation used fictional evidence in a controlled personal cybersecurity lab. It demonstrates foundational digital forensics principles rather than a full forensic acquisition or criminal investigation.

A hash mismatch establishes that file contents differ but does not independently establish who modified the file, why it was modified, or whether the modification was intentional.

## 9. Conclusion

This project strengthened my understanding of digital evidence integrity and the importance of preserving original evidence during forensic examinations. It serves as a foundation for future investigations and my continued development toward a career in digital forensics.
