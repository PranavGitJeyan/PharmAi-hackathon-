# PharmAI | Research search dashboard

A hackathon project for exploring publications, clinical trials and patents from one browser interface. The JavaScript frontend sends searches to an Express backend with separate routes for PubMed, Europe PMC, trials and patents.

## Run locally

With Node.js, npm and Python 3 installed, open two terminals at the repository root.

**1. Start the API on port 5000**

```sh
cd pharmai/backend
npm ci
npm start
```

**2. Serve the dashboard**

```sh
python -m http.server 8080 --directory pharmai/frontend
```

Open [the local dashboard](http://localhost:8080). Try a publication search and compare the returned titles with the original records. External services require network access and may enforce quotas.

## Explore the implementation

- [Server](pharmai/backend/server.js) registers the API routes.
- [Controllers](pharmai/backend/controllers/) handle source-specific requests.
- [Frontend](pharmai/frontend/) contains the search pages and browser scripts.

This prototype demonstrates API integration. Search results are leads for reading the original studies. The project does not evaluate clinical evidence or recommend treatment.
