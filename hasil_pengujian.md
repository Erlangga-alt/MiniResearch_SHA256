# SHA-256 Testing Results

## Test 1: Original vs Copied File
- Original file hash: 5038ECA3DC3F08F549B0AEF5C8AE03E887A1267861B9405A9C1DC43A8379E46A
- Copied file hash: 5038ECA3DC3F08F549B0AEF5C8AE03E887A1267861B9405A9C1DC43A8379E46A
- Result: MATCH (File integrity verified)

## Test 2: After File Modification
- Original file hash: 5038ECA3DC3F08F549B0AEF5C8AE03E887A1267861B9405A9C1DC43A8379E46A
- Modified copy hash: 9C462E2B4EDD428B3DE99E2DC750C542F7FF37F4BEB99CB34035A199EBB0BBF3
- Result: MISMATCH (File content changed)

## Conclusion
The SHA-256 hash values were compared to observe whether file copying and modification affected file integrity.

The copied file initially produced the same hash as the original file. After modification, the copied file produced a different hash value.
