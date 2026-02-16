# Python CI + Docker Lab

Tiny demo app + GitHub Actions workflow to run tests, build a Docker image, and push to Docker Hub.

Prereqs: GitHub account, Docker Hub account, Python 3.11+, Git, Docker (for local testing).

Quick local test:

```powershell
python app.py
pytest -q
docker build -t yourname/python-ci-lab:local .
docker run --rm yourname/python-ci-lab:local
```

To publish to GitHub and trigger CI:

```powershell
git init
git add .
git commit -m "init lab"
git branch -M main
git remote add origin https://github.com/<your-username>/python-ci-docker-lab.git
git push -u origin main
```

Set GitHub repository secrets: `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`.

Optional release tag:

```powershell
git tag v1.0.0
git push origin v1.0.0
```
