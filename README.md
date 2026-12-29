![keeping up with the JSONs](banner.png)

# SoftProof

**Anyone can say their software works. SoftProof films it being tested.**

SoftProof takes the exact zip a buyer would get, unpacks it in an empty folder, runs its tests, starts it, films it working and writes down every result, including what it couldn't show.

![SoftProof](softproof.jpg)

[Watch the demo](https://keepingupwiththejsons.online/#softproof) | [Read SoftProof's own test report](SoftProof_Proof_of_Testing.pdf)

## What it does

1. **Fingerprints the zip.** It records the zip's SHA-256. Change one character and the fingerprint changes.
2. **Unpacks it fresh.** It checks every delivered file against the package list.
3. **Sets it up like a buyer would.** New settings and the product's own install steps.
4. **Runs the product's own tests.** The real pass and fail counts go into the report.
5. **Films it working.** The fingerprint is in the corner of every frame.
6. **Scans the video.** It looks for personal details, keys and source code, then writes the report.

## It had to prove itself too

- 85 of 85 of its own tests passed
- 189 delivered files matched
- Changing one word in a signed proof made the check fail, as it should

## What it can't tell you

- It's my own tool, not an outside certifier.
- A pass shows the software worked in the conditions recorded. It doesn't promise every setup will work.
- A matching fingerprint shows you have the same file. It doesn't prove who owns it.
- Docker, macOS and Linux weren't shown in the recorded run.

## Is the code here?

No. This page shows what SoftProof does. The source code isn't public.

## What it has tested

SoftProof isn't for sale. I built it to test the 15 products I'm selling, and each one has its own page, video and test report.

[See the 15 products](https://github.com/withtheJSONs/products)

## Work with me

If you run a marketplace or build software, and have an idea for SoftProof, [send me a message](https://keepingupwiththejsons.online/#form). I'm also on X at [@withtheJSONs](https://x.com/withtheJSONs).

© 2026 keeping up with the JSONs. All rights reserved.
