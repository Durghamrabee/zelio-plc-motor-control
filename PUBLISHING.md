# Complete this GitHub release

This repository already has its README and technical documentation.

The **original binary assets remain pending** because the available GitHub integration does not accept local PDF, PNG or proprietary Zelio binaries as direct file uploads:

1. `source/Project_01_Start_Stop.zm2`
2. `docs/Project_01_Start_Stop.pdf`
3. `docs/images/ladder-page-2.png`
4. `docs/images/ladder-page-3.png`

Download the prepared **zelio-plc-motor-control-github-ready.zip** from the ChatGPT conversation. Extract it and upload **only the four paths above** through GitHub's `Add file → Upload files` control, preserving the relative folders. The other documentation is already committed to `main`.

**Recommended:** Use local git to preserve nested paths:

```bash
git clone https://github.com/Durghamrabee/zelio-plc-motor-control.git
cd zelio-plc-motor-control
# copy the four original binary files into the matching folders
git add source/Project_01_Start_Stop.zm2 docs/Project_01_Start_Stop.pdf docs/images/
git commit -m "assets: add original Zelio source and report"
git push origin main
```

The expected SHA-256 values for the original Zelio and report are recorded in [SHA256SUMS.txt](SHA256SUMS.txt). Never claim that the original binary source was committed before verifying its presence in the repository.
