# TP6 answers: Supply Chain and Measurement

Team members:
- Hadji Youcef Houssem Eddine
- Aidi Youcef Abdelkader
- Zernouh Lakhdar

## Exercise 1: What is in the image

**(a)** Packages in the SBOM: **126** (125 found, plus one entry for the image itself). By type: **87 deb, 25 Python, 13 other** (the Python interpreter and 12 "Simple Launcher" executables). Declared in `requirements.txt`: **7**.

**(b)** `requirements.txt` lists only our direct Python dependencies. The SBOM lists everything in the image:
- Python (25 entries): our 7 direct dependencies, 15 transitive ones, our own application (`ctf-scoreboard`) and `pip`, which appears twice (base image and virtual environment).
- Operating system (87 packages): the Debian packages of the `python:3.12-slim` base image.

**(c)** `pip-audit -r requirements.txt` could only see Python packages (the direct ones and the transitive ones it resolves). It could not see the operating-system packages.

## Exercise 2: Scan the list

**(a)** Grype (`--only-fixed`): **31 high, 0 critical** (27 in the three OpenSSL packages, 4 in `libc6`/`libc-bin`). Trivy in TP3 (`--ignore-unfixed`): **2 high, 0 critical** (both in `zlib1g`). The images and scan dates differ, so this is not a strict comparison. Without `--only-fixed`, Grype counts 89 high.

**(b)** The scanners use different vulnerability databases and matching rules, and may rate the same advisory with a different severity.

**(c)** We can scan the stored SBOM again and know at once whether the released image contains the affected package and version, without rebuilding or pulling the image.

## Exercise 3: Prove where the image comes from

**(a)** The attestation binds the image digest to:
- the repository `githubaidiyoucef/devops-project`;
- the workflow `.github/workflows/ci.yml`;
- the commit `af7caeaf6da5e3dab96a1c221758b77da61c32d1` on `refs/heads/main`;
- the GitHub Actions run that built it, triggered by a push.

The check on `nginx:latest` fails because it has no attestation from our repository.

**(b)** It does not prove that the image is safe: the code or its dependencies can still be vulnerable or malicious.

**(c)** `id-token: write` lets the job request a short-lived OIDC token that proves its identity. Sigstore issues a short-lived certificate for that identity, the statement is signed with a temporary key, and the key is discarded.

## Exercise 4: Deploy exactly this image

**(a)** A tag, even a commit SHA, can be moved to another image by anyone with write access to the registry package (or with a stolen token). A digest is the hash of the content, so **nobody** can make it point to something else.

**(b)** We add the commit SHA as a comment next to the digest, and name it in the `deploy:` commit history.

## Exercise 5: Measure our team

**(a)**

| Metric | Value | Source | Assumption |
|---|---|---|---|
| Deployment frequency | 5 deployments between 2026-12-01 and 2026-12-13 (4 on 12-01, 1 on 12-13) | `git log origin/deploy` (`deploy:` commits) | each `deploy:` commit is one successful deployment |
| Lead time for changes | about 32 min (31 min 43 s), plus Argo CD sync | merge `af7caea` on `main` (12:56:46) to `deploy:` commit `d8244b5` (13:28:29), on 2026-12-13 | one change is representative, and it is live once Argo CD has synced |
| Change failure rate | 1 / 5 = 20 % | `Revert` commits divided by `deploy:` commits | every failure was reverted, and only failures were reverted |
| Time to restore | 7 min 39 s | commit `46fa6f7` (13:59:13) to revert `73d64ab` (14:06:52) | the incident starts at the bad commit and ends at the revert |

The failure in this history was injected on purpose, so these numbers describe an exercise, not real production.

**(b)** Time to restore cannot be measured honestly: Git records commit times, not when users were affected or when service came back. We should record the time of detection and the time of confirmed recovery for each incident. The number of pipeline runs that succeeded is not a change failure rate either.

**(c)** A team could (1) remove or skip tests and scans to make the pipeline faster, or (2) approve pull requests without reading them. Deployments become more frequent and the software gets worse.
