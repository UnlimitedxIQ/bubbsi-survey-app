# Bubbsi Survey - Setup Guide

## Step 1: Create Supabase Project

1. Go to https://supabase.com and sign up (free)
2. Click "New Project"
3. Name it: `bubbsi-survey`
4. Set a database password (save it somewhere)
5. Choose region closest to you
6. Click "Create new project" and wait for it to spin up

## Step 2: Create the Database Table

1. In your Supabase dashboard, click **SQL Editor** (left sidebar)
2. Click **New Query**
3. Paste this SQL and click **Run**:

```sql
CREATE TABLE survey_responses (
  id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  responses JSONB NOT NULL
);

ALTER TABLE survey_responses ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Allow anonymous inserts"
  ON survey_responses
  FOR INSERT
  TO anon
  WITH CHECK (true);

CREATE POLICY "Allow anonymous select"
  ON survey_responses
  FOR SELECT
  TO anon
  USING (true);
```

## Step 3: Get Your Supabase Credentials

1. Go to **Settings** > **API** in Supabase dashboard
2. Copy these two values:
   - **Project URL** (looks like: https://xxxxx.supabase.co)
   - **anon public** key (under "Project API keys")
3. Open `index.html` and replace:
   - `YOUR_SUPABASE_URL` with your Project URL
   - `YOUR_SUPABASE_ANON_KEY` with your anon key

## Step 4: Deploy to Vercel

Option A - Via Vercel CLI:
```bash
cd bubbsi-survey-app
npx vercel
```

Option B - Via Vercel Dashboard:
1. Push this folder to a GitHub repo
2. Go to vercel.com > New Project > Import the repo
3. Deploy

Option C - Drag and drop:
1. Go to vercel.com/new
2. Drag the `bubbsi-survey-app` folder into the browser

## Step 5: Share Your Survey

Your live URL will be something like: `https://bubbsi-survey-app.vercel.app`
Share this link in parent groups using the distribution messages!

## Step 6: View Responses

Go to Supabase > Table Editor > survey_responses
All responses will appear there with timestamps!

You can also export to CSV from the Table Editor.
