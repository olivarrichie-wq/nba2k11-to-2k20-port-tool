NBA 2K11 -> NBA 2K20 IFF PORTER (Prototype 0.1)

WHAT THIS BUILD DOES
- Reads both .iff files and checks the leading signature
- Reports file sizes, header bytes, SHA-256 hashes
- Writes a JSON diagnostic report
- Runs with Python 3 on PC or Android Termux

WHAT IT DOES NOT DO YET
- Does not create a game-ready converted IFF
- Does not blindly copy binary payloads between incompatible versions
- Does not claim that shared magic means shared internal structure

RUN
python porter.py Neytiri.iff png8087.iff

OPTIONAL REPORT PATH
python porter.py Neytiri.iff png8087.iff -o report.json

Based on the uploaded samples:
Neytiri.iff (2K11 source): 2,355,994 bytes
png8087.iff (2K20 reference): 1,384,448 bytes
Both begin with 94 EF 3B FF. Their file sizes differ, so further structural
analysis and asset-specific chunk mapping is required before actual conversion.
