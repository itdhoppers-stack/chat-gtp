# ChatGPT Clone

## Deployment Steps

1. Create a new GitHub repository
2. Upload all these files to your repository
3. On Railway.app, click 'New Project' → 'Deploy from GitHub'
4. Link your GitHub repo
5. Add Environment Variable:
   - `OPENAI_API_KEY` = Your OpenAI API Key
6. Click Deploy and open your app URL

## Run Locally

```bash
npm install
cp .env.example .env
# Add your OpenAI key in .env
npm start
```
