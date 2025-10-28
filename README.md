supabase-react-tasks/
├─ .env.example
├─ package.json
├─ vite.config.js
├─ index.html
├─ README.md
└─ src/
   ├─ main.jsx
   ├─ App.jsx
   ├─ supabaseClient.js
   ├─ styles.css
   └─ components/
      ├─ Auth.jsx
      ├─ TaskForm.jsx
      └─ TaskList.jsx
      {
  "name": "supabase-react-tasks",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "@supabase/supabase-js": "^2.27.0",
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.0.0",
    "vite": "^5.0.0"
  }
}
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
})
<!doctype html>
<html>
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width,initial-scale=1.0" />
    <title>Supabase Tasks</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
VITE_SUPABASE_URL=https://your-project-ref.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
import { createClient } from '@supabase/supabase-js'

const url = import.meta.env.VITE_SUPABASE_URL
const anonKey = import.meta.env.VITE_SUPABASE_ANON_KEY

export const supabase = createClient(url, anonKey)
import React from 'react'
import { createRoot } from 'react-dom/client'
import App from './App'
import './styles.css'

createRoot(document.getElementById('root')).render(<App />)
body {
  font-family: Arial, sans-serif;
  background: #f7f7fb;
  color: #222;
  margin: 0;
  padding: 20px;
}
.container {
  max-width: 720px;
  margin: 0 auto;
  background: #fff;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.06);
}
h1 { margin-top: 0; }
.topbar {
  display:flex;
  justify-content:space-between;
  align-items:center;
  margin-bottom:10px;
}
button {
  padding:8px 12px;
  border: none;
  background: #1976d2;
  color: white;
  border-radius: 6px;
  cursor: pointer;
}
input, textarea, select {
  width:100%;
  padding:8px;
  margin:6px 0 12px 0;
  box-sizing:border-box;
  border-radius:6px;
  border:1px solid #ddd;
}
.card {
  border:1px solid #eee;
  padding:12px;
  border-radius:6px;
  margin-bottom:10px;
  display:flex;
  justify-content:space-between;
  align-items:center;
}
.form-row { display:flex; gap:8px; align-items:center; }
.small { width:120px; }
import React, { useState } from 'react'
import { supabase } from '../supabaseClient'

export default function Auth() {
  const [email, setEmail] = useState('')
  const [password, setPassword] = useState('')
  const [isRegister, setIsRegister] = useState(false)
  const [loading, setLoading] = useState(false)
  const [message, setMessage] = useState('')

  async function handleAuth(e) {
    e.preventDefault()
    setLoading(true)
    setMessage('')
    try {
      if (isRegister) {
        const { error } = await supabase.auth.signUp({ email, password })
        if (error) throw error
        setMessage('Confirme seu e-mail (se aplicável) e faça login.')
      } else {
        const { error } = await supabase.auth.signInWithPassword({ email, password })
        if (error) throw error
        setMessage('Logado com sucesso.')
      }
    } catch (err) {
      setMessage(err.message)
    } finally {
      setLoading(false)
    }
  }

  return (
    <div>
      <h2>{isRegister ? 'Cadastro' : 'Login'}</h2>
      <form onSubmit={handleAuth}>
        <input required type="email" placeholder="E-mail" value={email} onChange={e=>setEmail(e.target.value)} />
        <input required minLength={6} type="password" placeholder="Senha (mín 6)" value={password} onChange={e=>setPassword(e.target.value)} />
        <div style={{display:'flex', gap:8}}>
          <button type="submit" disabled={loading}>{loading ? 'Aguarde...' : (isRegister ? 'Cadastrar' : 'Entrar')}</button>
          <button type="button" onClick={() => setIsRegister(!isRegister)} style={{background:'#aaa'}}> {isRegister ? 'Já tenho conta' : 'Registrar'} </button>
        </div>
      </form>
      {message && <p>{message}</p>}
    </div>
  )
}
import React, { useState } from 'react'
import { supabase } from '../supabaseClient'

export default function TaskForm({ user }) {
  const [title, setTitle] = useState('')
  const [description, setDescription] = useState('')
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState('')

  async function handleCreate(e) {
    e.preventDefault()
    setError('')
    if (!title.trim()) {
      setError('Título é obrigatório.')
      return
    }
    setLoading(true)
    try {
      const { error } = await supabase.from('tasks').insert({
        title,
        description,
        status: 'pendente',
        user_id: user.id
      })
      if (error) throw error
      setTitle('')
      setDescription('')
      // dispatch an event to let TaskList refresh
      window.dispatchEvent(new Event('tasks:updated'))
    } catch (err) {
      setError(err.message)
    } finally {
      setLoading(false)
    }
  }

  return (
    <div>
      <h3>Criar Tarefa</h3>
      <form onSubmit={handleCreate}>
        <input placeholder="Título" value={title} onChange={e=>setTitle(e.target.value)} />
        <textarea placeholder="Descrição (opcional)" value={description} onChange={e=>setDescription(e.target.value)} />
        <div style={{display:'flex', gap:8}}>
          <button type="submit" disabled={loading}>{loading ? 'Salvando...' : 'Salvar'}</button>
        </div>
        {error && <p style={{color:'red'}}>{error}</p>}
      </form>
    </div>
  )
}
import React, { useEffect, useState } from 'react'
import { supabase } from '../supabaseClient'

export default function TaskList({ user }) {
  const [tasks, setTasks] = useState([])
  const [loading, setLoading] = useState(true)
  const [editing, setEditing] = useState(null)
  const [title, setTitle] = useState('')
  const [description, setDescription] = useState('')
  const [status, setStatus] = useState('pendente')

  async function fetchTasks() {
    setLoading(true)
    const { data, error } = await supabase
      .from('tasks')
      .select('*')
      .eq('user_id', user.id)
      .order('created_at', { ascending: false })
    if (error) console.error(error)
    else setTasks(data)
    setLoading(false)
  }

  useEffect(() => {
    fetchTasks()
    const onUpdate = () => fetchTasks()
    window.addEventListener('tasks:updated', onUpdate)
    return () => window.removeEventListener('tasks:updated', onUpdate)
  }, [])

  async function removeTask(id) {
    if (!confirm('Excluir tarefa?')) return
    const { error } = await supabase.from('tasks').delete().eq('id', id)
    if (error) return alert(error.message)
    fetchTasks()
  }

  function startEdit(t) {
    setEditing(t.id)
    setTitle(t.title)
    setDescription(t.description || '')
    setStatus(t.status)
  }

  async function saveEdit(e) {
    e.preventDefault()
    const { error } = await supabase.from('tasks').update({
      title, description, status
    }).eq('id', editing)
    if (error) return alert(error.message)
    setEditing(null)
    fetchTasks()
  }

  if (loading) return <p>Carregando...</p>
  if (!tasks.length) return <p>Nenhuma tarefa cadastrada.</p>

  return (
    <div>
      <h3>Minhas Tarefas</h3>
      {tasks.map(t => (
        <div key={t.id} className="card">
          {editing === t.id ? (
            <form onSubmit={saveEdit} style={{flex:1}}>
              <input value={title} onChange={e=>setTitle(e.target.value)} />
              <textarea value={description} onChange={e=>setDescription(e.target.value)} />
              <div className="form-row">
                <select value={status} onChange={e=>setStatus(e.target.value)} className="small">
                  <option value="pendente">pendente</option>
                  <option value="concluido">concluído</option>
                </select>
                <button type="submit">Salvar</button>
                <button type="button" onClick={()=>setEditing(null)} style={{background:'#aaa'}}>Cancelar</button>
              </div>
            </form>
          ) : (
            <>
              <div style={{flex:1}}>
                <strong>{t.title}</strong>
                <div>{t.description}</div>
                <small>{t.status} • {new Date(t.created_at).toLocaleString()}</small>
              </div>
              <div style={{display:'flex', gap:8}}>
                <button onClick={()=>startEdit(t)}>Editar</button>
                <button onClick={()=>removeTask(t.id)} style={{background:'#e53935'}}>Excluir</button>
              </div>
            </>
          )}
        </div>
      ))}
    </div>
  )
}
-- 1) Cria a tabela
create table if not exists public.tasks (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references auth.users(id) not null,
  title text not null,
  description text,
  status text not null default 'pendente',
  created_at timestamptz default now()
);

-- 2) Habilita Row Level Security
alter table public.tasks enable row level security;

-- 3) Política: permitir SELECT apenas para owner
create policy "Select own tasks" on public.tasks
  for select using (auth.uid() = user_id);

-- 4) Política: permitir INSERT apenas quando user_id = auth.uid()
create policy "Insert own tasks" on public.tasks
  for insert with check (auth.uid() = user_id);

-- 5) Política: permitir UPDATE apenas para owner
create policy "Update own tasks" on public.tasks
  for update using (auth.uid() = user_id) with check (auth.uid() = user_id);

-- 6) Política: permitir DELETE apenas para owner
create policy "Delete own tasks" on public.tasks
  for delete using (auth.uid() = user_id);
  # Supabase + React — Gerenciador de Tarefas

Projeto simples para o teste técnico: autenticação (Supabase Auth) + CRUD de tarefas.

## Tecnologias
- React (Vite)
- Supabase (Auth + Postgres + Row Level Security)

## Como configurar (local)
1. Clone o repositório:
   ```bash
   git clone https://github.com/SEU_USUARIO/supabase-react-tasks.git
   cd supabase-react-tasks
   cp .env.example .env
   


