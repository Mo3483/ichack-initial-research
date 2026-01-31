# Battle-Tested Tech Stack for ICHack 2026

**Goal:** Maximum productivity with minimum infrastructure headaches for a team of relatively inexperienced students.

## The Stack

```
┌─────────────────────────────────────────────────────────────┐
│                         FRONTEND                             │
│  Next.js 14+ (App Router) + TypeScript + Tailwind CSS       │
│  Deployed on: Vercel (free tier, automatic deploys)         │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                          BACKEND                             │
│  Option A: Next.js API Routes (simplest - same repo)        │
│  Option B: Python FastAPI (if heavy AI/data processing)     │
│  Deployed on: Vercel (A) or Railway (B)                     │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                        AI LAYER                              │
│  Claude API (Anthropic) - primary LLM                       │
│  ElevenLabs - voice synthesis (if needed)                   │
│  OpenAI Whisper - speech-to-text (if needed)                │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                        DATABASE                              │
│  Supabase (PostgreSQL + Auth + Real-time + Vector Search)   │
│  Alternative: Firebase (if prefer NoSQL)                    │
└─────────────────────────────────────────────────────────────┘
```

---

## Why This Stack?

### Next.js + Vercel
- **Zero config deployment** - `git push` and it's live
- **API routes built-in** - No separate backend needed for simple projects
- **Free tier is generous** - Handles hackathon traffic easily
- **TypeScript by default** - Catches errors before runtime

### Tailwind CSS
- **No CSS files to manage** - Style directly in JSX
- **Consistent design** - Built-in design system
- **Copy-paste UI** - Tons of free components (shadcn/ui, Tailwind UI)

### Supabase
- **PostgreSQL** - Real database, not toy tier
- **Auth built-in** - User login in minutes
- **Real-time subscriptions** - Live updates without WebSocket code
- **Vector search** - pgvector for RAG (replaces IRIS from 2025)
- **Free tier** - 500MB database, 1GB storage

### Claude API
- **Best reasoning** - Handles complex tasks better than alternatives
- **Sponsor** - Will have credits available
- **Simple SDK** - Easy to integrate

---

## Pre-Hackathon Setup Checklist

### Accounts to Create (Do This NOW)

| Priority | Account | URL | Why |
|----------|---------|-----|-----|
| **CRITICAL** | GitHub | github.com | Version control |
| **CRITICAL** | Vercel | vercel.com | Deployment |
| **CRITICAL** | Anthropic | console.anthropic.com | Claude API |
| **CRITICAL** | Supabase | supabase.com | Database |
| HIGH | ElevenLabs | elevenlabs.io | Voice AI |
| HIGH | OpenAI | platform.openai.com | Whisper/backup LLM |
| MEDIUM | Railway | railway.app | Python backend if needed |
| MEDIUM | Firebase | firebase.google.com | Alternative DB |
| LOW | Pinecone | pinecone.io | Alternative vector DB |

### API Keys to Have Ready

Create a `.env.local` template:
```bash
# AI
ANTHROPIC_API_KEY=sk-ant-...
OPENAI_API_KEY=sk-...
ELEVENLABS_API_KEY=...

# Database
NEXT_PUBLIC_SUPABASE_URL=https://xxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...
SUPABASE_SERVICE_ROLE_KEY=eyJ...

# Optional
GOOGLE_CLOUD_API_KEY=...
```

### Local Development Setup

```bash
# 1. Install Node.js 20+ (use nvm)
nvm install 20
nvm use 20

# 2. Install pnpm (faster than npm)
npm install -g pnpm

# 3. Test create-next-app
pnpm create next-app@latest test-app --typescript --tailwind --eslint --app --src-dir

# 4. Install Python 3.11+ (for any Python needs)
# Windows: Download from python.org
# Mac: brew install python@3.11

# 5. Install Claude SDK
pip install anthropic
```

---

## Project Template

Create this structure before the hackathon:

```
my-ichack-project/
├── src/
│   ├── app/
│   │   ├── page.tsx          # Home page
│   │   ├── layout.tsx        # Root layout
│   │   ├── globals.css       # Tailwind imports
│   │   └── api/
│   │       ├── chat/
│   │       │   └── route.ts  # Claude API endpoint
│   │       └── health/
│   │           └── route.ts  # Health check
│   ├── components/
│   │   └── ui/               # Reusable components
│   └── lib/
│       ├── claude.ts         # Claude client
│       ├── supabase.ts       # Supabase client
│       └── utils.ts          # Utilities
├── .env.local                # API keys (git-ignored)
├── .env.example              # Template for team
├── package.json
├── tailwind.config.ts
└── tsconfig.json
```

### Ready-to-Use Claude Integration

`src/lib/claude.ts`:
```typescript
import Anthropic from '@anthropic-ai/sdk';

const anthropic = new Anthropic({
  apiKey: process.env.ANTHROPIC_API_KEY,
});

export async function chat(prompt: string, systemPrompt?: string) {
  const response = await anthropic.messages.create({
    model: 'claude-sonnet-4-20250514',
    max_tokens: 1024,
    system: systemPrompt || 'You are a helpful assistant.',
    messages: [{ role: 'user', content: prompt }],
  });

  return response.content[0].type === 'text'
    ? response.content[0].text
    : '';
}

export async function chatWithHistory(
  messages: { role: 'user' | 'assistant'; content: string }[],
  systemPrompt?: string
) {
  const response = await anthropic.messages.create({
    model: 'claude-sonnet-4-20250514',
    max_tokens: 1024,
    system: systemPrompt || 'You are a helpful assistant.',
    messages,
  });

  return response.content[0].type === 'text'
    ? response.content[0].text
    : '';
}
```

### Ready-to-Use Supabase Integration

`src/lib/supabase.ts`:
```typescript
import { createClient } from '@supabase/supabase-js';

const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL!;
const supabaseAnonKey = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!;

export const supabase = createClient(supabaseUrl, supabaseAnonKey);

// For server-side with service role
export function createServiceClient() {
  return createClient(
    supabaseUrl,
    process.env.SUPABASE_SERVICE_ROLE_KEY!
  );
}
```

### Ready-to-Use API Route

`src/app/api/chat/route.ts`:
```typescript
import { NextRequest, NextResponse } from 'next/server';
import { chat } from '@/lib/claude';

export async function POST(request: NextRequest) {
  try {
    const { prompt, systemPrompt } = await request.json();

    if (!prompt) {
      return NextResponse.json(
        { error: 'Prompt is required' },
        { status: 400 }
      );
    }

    const response = await chat(prompt, systemPrompt);
    return NextResponse.json({ response });

  } catch (error) {
    console.error('Chat error:', error);
    return NextResponse.json(
      { error: 'Internal server error' },
      { status: 500 }
    );
  }
}
```

---

## Deployment Checklist

### Vercel Deployment (2 minutes)

1. Push code to GitHub
2. Go to vercel.com → Import Project
3. Select your repo
4. Add environment variables (copy from `.env.local`)
5. Click Deploy

**That's it.** Every `git push` automatically deploys.

### Supabase Setup (5 minutes)

1. Create project at supabase.com
2. Go to Settings → API → Copy URL and anon key
3. Create tables in SQL Editor or Table Editor
4. Enable Row Level Security (RLS) for production

**Simple table for storing data:**
```sql
create table submissions (
  id uuid default gen_random_uuid() primary key,
  created_at timestamp with time zone default now(),
  user_input text not null,
  ai_response text,
  metadata jsonb
);

-- Enable real-time
alter publication supabase_realtime add table submissions;
```

---

## Common Patterns for Hackathons

### Pattern 1: Simple AI Chat Interface

```typescript
'use client';

import { useState } from 'react';

export default function ChatPage() {
  const [input, setInput] = useState('');
  const [response, setResponse] = useState('');
  const [loading, setLoading] = useState(false);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setLoading(true);

    const res = await fetch('/api/chat', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ prompt: input }),
    });

    const data = await res.json();
    setResponse(data.response);
    setLoading(false);
  };

  return (
    <div className="max-w-2xl mx-auto p-4">
      <form onSubmit={handleSubmit} className="space-y-4">
        <textarea
          value={input}
          onChange={(e) => setInput(e.target.value)}
          className="w-full p-2 border rounded"
          placeholder="Enter your prompt..."
          rows={4}
        />
        <button
          type="submit"
          disabled={loading}
          className="px-4 py-2 bg-blue-500 text-white rounded disabled:opacity-50"
        >
          {loading ? 'Processing...' : 'Submit'}
        </button>
      </form>
      {response && (
        <div className="mt-4 p-4 bg-gray-100 rounded">
          {response}
        </div>
      )}
    </div>
  );
}
```

### Pattern 2: RAG with Supabase Vector Search

```sql
-- Enable pgvector extension in Supabase
create extension if not exists vector;

-- Create documents table with embeddings
create table documents (
  id uuid default gen_random_uuid() primary key,
  content text not null,
  embedding vector(1536)  -- OpenAI embedding size
);

-- Create similarity search function
create or replace function match_documents(
  query_embedding vector(1536),
  match_count int default 5
)
returns table (id uuid, content text, similarity float)
language plpgsql
as $$
begin
  return query
  select
    documents.id,
    documents.content,
    1 - (documents.embedding <=> query_embedding) as similarity
  from documents
  order by documents.embedding <=> query_embedding
  limit match_count;
end;
$$;
```

### Pattern 3: Real-time Updates with Supabase

```typescript
'use client';

import { useEffect, useState } from 'react';
import { supabase } from '@/lib/supabase';

export default function RealtimeFeed() {
  const [items, setItems] = useState<any[]>([]);

  useEffect(() => {
    // Initial fetch
    supabase
      .from('submissions')
      .select('*')
      .order('created_at', { ascending: false })
      .then(({ data }) => setItems(data || []));

    // Subscribe to real-time updates
    const channel = supabase
      .channel('submissions')
      .on(
        'postgres_changes',
        { event: 'INSERT', schema: 'public', table: 'submissions' },
        (payload) => {
          setItems((current) => [payload.new, ...current]);
        }
      )
      .subscribe();

    return () => {
      supabase.removeChannel(channel);
    };
  }, []);

  return (
    <div className="space-y-4">
      {items.map((item) => (
        <div key={item.id} className="p-4 border rounded">
          {item.user_input}
        </div>
      ))}
    </div>
  );
}
```

---

## What NOT to Do

### Avoid These Time Sinks

| Don't | Why | Do Instead |
|-------|-----|------------|
| Docker during hackathon | Complex setup, debugging | Vercel/Railway handles it |
| Custom auth system | Security nightmare | Supabase Auth / Clerk |
| Raw CSS | Slow, inconsistent | Tailwind CSS |
| MongoDB | Schema flexibility not worth setup | Supabase PostgreSQL |
| Microservices | Over-engineering | Monolith in Next.js |
| GraphQL | Overkill for hackathon | REST API routes |
| Kubernetes | Way over-engineered | Vercel serverless |
| Custom WebSocket server | Complex to debug | Supabase real-time |

### Common Mistakes

1. **Spending 2+ hours on setup** - Should be <30 min with this stack
2. **Building features you won't demo** - Focus on demo path
3. **Fixing edge cases** - Happy path only for hackathon
4. **Perfect code quality** - Ship working code, refactor later (never)
5. **Complex state management** - useState is fine for 24 hours

---

## Team Workflow

### Git Strategy (Keep It Simple)

```bash
# Everyone works on main (yes, really - it's 24 hours)
git pull origin main
# Make changes
git add .
git commit -m "Add chat feature"
git push origin main

# If conflict:
git pull --rebase origin main
# Fix conflicts
git push origin main
```

### Task Division for 4-Person Team

| Person | Role | Focus |
|--------|------|-------|
| **Person 1** | Frontend Lead | UI, components, styling |
| **Person 2** | Backend/AI | API routes, Claude integration |
| **Person 3** | Data/Integration | Database, external APIs |
| **Person 4** | Demo/Polish | Presentation, edge cases, testing |

### Communication

- Use Discord/Slack channel for team
- Screen share for debugging
- 2-hour check-ins: "What did you do? What's blocking you?"

---

## Emergency Fixes

### "Vercel deployment failed"
```bash
# Check build locally first
pnpm build
# Usually: missing env variable or TypeScript error
```

### "Claude API not working"
```typescript
// Check API key is set
console.log('Key exists:', !!process.env.ANTHROPIC_API_KEY);

// Check rate limits - use smaller model for testing
model: 'claude-3-5-haiku-20241022'  // Cheaper, faster
```

### "Supabase connection failed"
```typescript
// Check URL format
console.log('URL:', process.env.NEXT_PUBLIC_SUPABASE_URL);
// Should be: https://xxxxx.supabase.co (no trailing slash)
```

### "Everything is broken"
1. `git stash` - Save your changes
2. `git checkout main` - Go back to working state
3. `git stash pop` - Reapply changes one by one
4. Or just start fresh component - 24 hours, don't debug forever

---

## Final Pre-Hackathon Checklist

### 48 Hours Before

- [ ] All accounts created and verified
- [ ] API keys generated and tested locally
- [ ] Next.js template created and deploying to Vercel
- [ ] Supabase project created with test table
- [ ] Team has access to all repos/services
- [ ] `.env.example` committed with all required variables

### Night Before

- [ ] Laptop charged, charger packed
- [ ] Development environment working (`pnpm dev` runs)
- [ ] Can deploy to Vercel from your machine
- [ ] Team Discord/Slack channel set up
- [ ] Read the track descriptions when released

### Hackathon Morning

- [ ] Pull latest template code
- [ ] Verify all API keys still work
- [ ] Pick your track
- [ ] Start building immediately - setup should be DONE
