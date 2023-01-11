Documentation for deployment (in-progress).

## AI4Bharat instances

### Beta

Early-version of the new Chitralekha platform. (Will be made as `dev` once v1 is released)

- Frontend: https://beta.chitralekha.ai4bharat.org
  - Repo_Branch: https://github.com/AI4Bharat/Chitralekha-Frontend/tree/master
  - Deployment mode: GitHub Pages (automated)
- Backend: https://backend.beta.chitralekha.ai4bharat.org
  - Repo_Branch: https://github.com/AI4Bharat/Chitralekha-Backend/tree/beta
  - Deployment mode: Manual

### Lightweight version

Old Chitralekha tool (which might soon be depreceated)

- Frontend: https://lite.chitralekha.ai4bharat.org
  - Repo_Branch: https://github.com/AI4Bharat/Chitralekha-Frontend-Lite
  - Deployment mode: GitHub Pages (automated)
- Backend: https://backend.lite.chitralekha.ai4bharat.org/
  - Repo_Branch: https://github.com/AI4Bharat/Chitralekha-Backend/tree/lite
  - Deployment mode: Manual

### Recruitment version

Another instance of Old Chitralekha, but without ASR, NMT and login features which we use to evaluate candidates who interview for transcriptionist role at AI4Bharat.

- Frontend: https://transcription.recruitment.ai4bharat.org
  - Repo_Branch: Same master of old-Chitralekha, but set env variable: `REACT_APP_LITE=true`
  - Deployment mode: Manual, to Azure
- Backend: Same as old-Chitralekha tool
