# Publishing Checklist

Use this checklist before adding the case study to LinkedIn Featured.

## Recommended Host

Create a separate public GitHub repository:

```text
ubuntu-sentinel-case-study
```

Copy only these files into that repository:

```text
index.html
README.md
PUBLISHING_CHECKLIST.md
.nojekyll
assets/
```

Do not copy the private Ubuntu Sentinel source repository.

## GitHub Pages Setup

1. Open the public case study repository on GitHub.
2. Go to Settings.
3. Go to Pages.
4. Set Source to `Deploy from a branch`.
5. Select branch `main`.
6. Select folder `/ (root)`.
7. Save.

Your public URL will look like:

```text
https://<your-github-username>.github.io/ubuntu-sentinel-case-study/
```

## LinkedIn Featured Item

Title:

```text
Designing Ubuntu Sentinel: Architecture Decisions and Lessons Learned
```

Description:

```text
A public no-source-code case study on designing Ubuntu Sentinel: a low-bandwidth,
validation-gated community intelligence platform for transformative peace.
Includes architecture, screenshots, stack choices, design decisions, and lessons learned.
```

## Final Privacy Check

- No source code included.
- No private repository URL included.
- No real reporter or validator data included.
- No API keys, secrets, tokens, or deployment settings included.
- Screenshots are public-safe product illustrations.
