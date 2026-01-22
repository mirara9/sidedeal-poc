# Zero-Cost POC: Quick Start Guide
## Literally Start Today (2 Hours to Working App)

---

## FASTEST PATH

If you want to test the idea in **literally 2 hours**, here's the absolute minimal setup:

### Step 1: Database (5 minutes)
1. Go to https://supabase.com
2. Sign up with GitHub
3. Create new project (free tier)
4. Go to SQL Editor
5. Paste and execute:

```sql
CREATE TABLE wagers (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  creator_id TEXT NOT NULL,
  amount DECIMAL(10, 2),
  category VARCHAR(50),
  description TEXT,
  status VARCHAR(20) DEFAULT 'pending',
  winner_id TEXT,
  created_at TIMESTAMP DEFAULT now()
);

CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE,
  display_name VARCHAR(100),
  created_at TIMESTAMP DEFAULT now()
);
```

✅ **Done.** Your database has a REST API ready.

**Save these credentials:**
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`

---

### Step 2: Frontend (30 minutes)
1. Go to https://vercel.com
2. Sign up with GitHub
3. Click "Add New" → "Project"
4. Select "Next.js" template
5. Create repo: `sidedeal-poc`
6. Add environment variables from Supabase
7. Deploy

✅ **Done.** You have a live website at `https://sidedeal-poc.vercel.app`

---

### Step 3: Backend API (45 minutes)
1. In your Next.js project, create `app/api/wagers/route.ts`:

```typescript
import { createClient } from '@supabase/supabase-js'

const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.SUPABASE_SERVICE_KEY!
)

export async function GET() {
  const { data } = await supabase.from('wagers').select('*').limit(10)
  return Response.json(data)
}

export async function POST(req: Request) {
  const body = await req.json()
  const { data, error } = await supabase
    .from('wagers')
    .insert([{
      creator_id: body.creator_id || 'test-user',
      amount: body.amount,
      category: body.category,
      description: body.description,
      status: 'pending'
    }])
    .select()
  return Response.json({ data, error })
}
```

2. Create `app/page.tsx`:

```typescript
'use client'
import { useEffect, useState } from 'react'

export default function Home() {
  const [wagers, setWagers] = useState<any[]>([])
  const [amount, setAmount] = useState('')
  const [category, setCategory] = useState('esports')

  useEffect(() => {
    fetch('/api/wagers').then(r => r.json()).then(setWagers)
  }, [])

  const createWager = async () => {
    const res = await fetch('/api/wagers', {
      method: 'POST',
      body: JSON.stringify({
        amount: parseFloat(amount),
        category,
        description: `${amount} RM on ${category}`
      })
    })
    const json = await res.json()
    setWagers([...wagers, json.data?.[0]])
    setAmount('')
  }

  return (
    <div style={{ padding: '2rem', maxWidth: '800px', margin: '0 auto' }}>
      <h1>🎮 SideDeal POC</h1>
      <p>Total Wagers: {wagers.length}</p>
      
      <div style={{ marginBottom: '2rem', padding: '1rem', border: '1px solid #ccc', borderRadius: '8px' }}>
        <h2>Create Wager</h2>
        <input
          type="number"
          placeholder="Amount (RM)"
          value={amount}
          onChange={(e) => setAmount(e.target.value)}
          style={{ width: '100%', padding: '0.5rem', marginBottom: '0.5rem' }}
        />
        <select
          value={category}
          onChange={(e) => setCategory(e.target.value)}
          style={{ width: '100%', padding: '0.5rem', marginBottom: '0.5rem' }}
        >
          <option value="esports">Esports</option>
          <option value="sports">Sports</option>
          <option value="fitness">Fitness</option>
        </select>
        <button
          onClick={createWager}
          style={{
            width: '100%',
            padding: '0.75rem',
            backgroundColor: '#3B82F6',
            color: 'white',
            border: 'none',
            borderRadius: '4px',
            cursor: 'pointer'
          }}
        >
          Create Wager
        </button>
      </div>

      <h2>Active Wagers</h2>
      {wagers.map((w) => (
        <div key={w.id} style={{ padding: '1rem', marginBottom: '1rem', border: '1px solid #eee', borderRadius: '4px' }}>
          <p><strong>{w.category}</strong> - RM{w.amount}</p>
          <p>{w.description}</p>
          <p><small>{w.status}</small></p>
        </div>
      ))}
    </div>
  )
}
```

3. Push to GitHub
4. Vercel auto-deploys

✅ **Done.** Your API is live.

---

## TOTAL TIME: ~2 HOURS
## TOTAL COST: RM0

---

## Test It

1. Go to `https://sidedeal-poc.vercel.app`
2. Create a wager (RM100, Esports)
3. See it appear below
4. Refresh - it persists in Supabase
5. Share URL with a friend, ask them to test

---

## Next Steps

Once basic app works:
1. Add more features (QR codes, real-time, etc.)
2. Invite 5-10 friends to test
3. Collect feedback
4. Iterate

**That's it! You have a working POC in 2 hours for RM0.**

🚀