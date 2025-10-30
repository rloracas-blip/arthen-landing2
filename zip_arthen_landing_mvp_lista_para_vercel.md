A continuación tienes **todos los archivos** para un ZIP listo para subir a GitHub y desplegar en Vercel sin pasos extra. Crea una carpeta, respeta la **estructura** y copia/pega cada archivo.

---

## 📁 Estructura

```
arthen-landing/
├─ public/
│  └─ catalog.json
├─ src/
│  ├─ components/ui/
│  │  ├─ badge.tsx
│  │  ├─ button.tsx
│  │  ├─ card.tsx
│  │  ├─ dialog.tsx
│  │  ├─ input.tsx
│  │  ├─ label.tsx
│  │  ├─ select.tsx
│  │  └─ tabs.tsx
│  ├─ ArthenLanding.tsx
│  ├─ index.css
│  └─ main.tsx
├─ .github/workflows/ci.yml
├─ index.html
├─ package.json
├─ postcss.config.js
├─ tailwind.config.js
├─ tsconfig.json
├─ vite.config.ts
└─ vercel.json
```

---

## 📄 `package.json`

```json
{
  "name": "arthen-landing",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview --port 4173",
    "typecheck": "tsc --noEmit"
  },
  "dependencies": {
    "framer-motion": "^11.0.0",
    "lucide-react": "^0.441.0",
    "react": "^18.3.1",
    "react-dom": "^18.3.1"
  },
  "devDependencies": {
    "@types/react": "^18.3.3",
    "@types/react-dom": "^18.3.0",
    "autoprefixer": "^10.4.20",
    "postcss": "^8.4.47",
    "tailwindcss": "^3.4.13",
    "typescript": "^5.6.2",
    "vite": "^5.4.8"
  }
}
```

---

## 📄 `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx",
    "baseUrl": ".",
    "paths": { "@/*": ["src/*"] }
  },
  "include": ["src"]
}
```

---

## 📄 `vite.config.ts`

```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
})
```

---

## 📄 `tailwind.config.js`

```js
/** @type {import('tailwindcss').Config} */
export default {
  darkMode: ["class"],
  content: ["./index.html", "./src/**/*.{ts,tsx}"],
  theme: {
    extend: {
      borderRadius: { xl: "0.75rem", "2xl": "1rem" },
    },
  },
  plugins: [],
}
```

---

## 📄 `postcss.config.js`

```js
export default {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
}
```

---

## 📄 `index.html`

```html
<!doctype html>
<html lang="es">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Arthen — Bienestar sostenible</title>
    <!-- GA4 opcional: pega tu G-XXXX aquí si lo tienes -->
    <!-- <script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXX"></script>
    <script>window.dataLayer=window.dataLayer||[];function gtag(){dataLayer.push(arguments)};gtag('js',new Date());gtag('config','G-XXXX');</script> -->
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

---

## 📄 `src/index.css`

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

html, body, #root { height: 100%; }
.no-scrollbar::-webkit-scrollbar { display: none; }
.no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
```

---

## 📄 `src/main.tsx`

```tsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import './index.css'
import ArthenLanding from './ArthenLanding'

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <ArthenLanding />
  </React.StrictMode>
)
```

---

## 📄 `public/catalog.json`

```json
[
  { "id": "p1", "name": "ClimaSense A12", "price": 1199, "tag": "Más elegido",  "rating": 4.8, "img": "https://images.unsplash.com/photo-1558002038-1055907df827?q=80&w=1600&auto=format&fit=crop" },
  { "id": "p2", "name": "EcoTherm Aqua 80L", "price": 899,  "tag": "Top eficiencia", "rating": 4.7, "img": "https://images.unsplash.com/photo-1582719478250-c89cae4dc85b?q=80&w=1600&auto=format&fit=crop" },
  { "id": "p3", "name": "SilentBreeze S9", "price": 1399, "tag": "Silencioso",    "rating": 4.9, "img": "https://images.unsplash.com/photo-1503454537195-1dcabb73ffb9?q=80&w=1600&auto=format&fit=crop" },
  { "id": "p4", "name": "DesignGlow LUX", "price": 499, "tag": "Diseño", "rating": 4.6, "img": "https://images.unsplash.com/photo-1493666438817-866a91353ca9?q=80&w=1600&auto=format&fit=crop" }
]
```

---

## 📄 `src/components/ui/button.tsx`

```tsx
import * as React from 'react'

type Props = React.ButtonHTMLAttributes<HTMLButtonElement> & {
  variant?: 'default' | 'secondary' | 'ghost'
  size?: 'sm' | 'md' | 'lg' | 'icon'
}

const base = 'inline-flex items-center justify-center rounded-2xl font-medium transition-colors focus:outline-none focus-visible:ring-2 ring-offset-2'
const variants: Record<string,string> = {
  default: 'bg-[--petrol] text-white hover:bg-[#0c3e4b] ring-[--petrol] ring-offset-white',
  secondary: 'bg-white text-slate-900 hover:bg-slate-100 ring-slate-300',
  ghost: 'bg-transparent text-slate-700 hover:bg-slate-100 ring-slate-300'
}
const sizes: Record<string,string> = {
  sm: 'h-9 px-3 text-sm', md: 'h-10 px-4', lg: 'h-11 px-5 text-base', icon: 'h-10 w-10'
}

export const Button = React.forwardRef<HTMLButtonElement, Props>(function Button({variant='default', size='md', className='', ...props}, ref){
  return <button ref={ref} className={`${base} ${variants[variant]} ${sizes[size]} ${className}`} {...props} />
})
```

---

## 📄 `src/components/ui/card.tsx`

```tsx
import * as React from 'react'

export function Card({ className='', ...props }: React.HTMLAttributes<HTMLDivElement>) {
  return <div className={`rounded-2xl border border-slate-200 bg-white ${className}`} {...props} />
}
export function CardHeader({ className='', ...props }: React.HTMLAttributes<HTMLDivElement>) {
  return <div className={`p-4 border-b border-slate-200 ${className}`} {...props} />
}
export function CardTitle({ className='', ...props }: React.HTMLAttributes<HTMLHeadingElement>) {
  return <h3 className={`text-lg font-semibold ${className}`} {...props} />
}
export function CardContent({ className='', ...props }: React.HTMLAttributes<HTMLDivElement>) {
  return <div className={`p-4 ${className}`} {...props} />
}
```

---

## 📄 `src/components/ui/input.tsx`

```tsx
import * as React from 'react'
export const Input = React.forwardRef<HTMLInputElement, React.InputHTMLAttributes<HTMLInputElement>>(function Input(props, ref){
  return <input ref={ref} className="w-full h-10 rounded-xl border border-slate-300 px-3 text-sm focus:outline-none focus:ring-2 focus:ring-[--petrol]" {...props} />
})
```

---

## 📄 `src/components/ui/label.tsx`

```tsx
import * as React from 'react'
export function Label({ className='', ...props }: React.LabelHTMLAttributes<HTMLLabelElement>){
  return <label className={`text-sm text-slate-700 ${className}`} {...props} />
}
```

---

## 📄 `src/components/ui/badge.tsx`

```tsx
import * as React from 'react'
export function Badge({ className='', ...props }: React.HTMLAttributes<HTMLSpanElement>){
  return <span className={`inline-flex items-center rounded-full px-2 py-1 text-xs font-medium ${className}`} {...props} />
}
```

---

## 📄 `src/components/ui/dialog.tsx`

```tsx
import * as React from 'react'
import { createPortal } from 'react-dom'

export function Dialog({ open, onOpenChange, children }:{ open:boolean; onOpenChange:(v:boolean)=>void; children:React.ReactNode }){
  React.useEffect(() => {
    const esc = (e: KeyboardEvent) => e.key === 'Escape' && onOpenChange(false)
    document.addEventListener('keydown', esc)
    return () => document.removeEventListener('keydown', esc)
  }, [onOpenChange])
  if (!open) return null
  return createPortal(
    <div className="fixed inset-0 z-50 grid place-items-center">
      <div className="absolute inset-0 bg-black/50" onClick={() => onOpenChange(false)} />
      {children}
    </div>,
    document.body
  )
}

export function DialogContent({ className='', children }:{ className?:string; children:React.ReactNode }){
  return <div className={`relative z-10 w-[92vw] max-w-md rounded-2xl bg-white p-4 shadow-xl ${className}`}>{children}</div>
}
export function DialogHeader({ children }:{ children:React.ReactNode }){ return <div className="mb-2">{children}</div> }
export function DialogTitle({ children }:{ children:React.ReactNode }){ return <h3 className="text-lg font-semibold">{children}</h3> }
export const DialogTrigger = (props:any) => null // no-op en esta implementación
```

---

## 📄 `src/components/ui/tabs.tsx`

```tsx
import * as React from 'react'

const Ctx = React.createContext<{value:string,setValue:(v:string)=>void}|null>(null)
export function Tabs({ value, onValueChange, children }:{ value:string; onValueChange:(v:string)=>void; children:React.ReactNode }){
  const [val, setVal] = React.useState(value)
  React.useEffect(()=>onValueChange(val),[val])
  return <Ctx.Provider value={{value:val,setValue:setVal}}>{children}</Ctx.Provider>
}
export function TabsList({ className='', children }:{ className?:string; children:React.ReactNode }){
  return <div className={`inline-flex rounded-xl border p-1 bg-white ${className}`}>{children}</div>
}
export function TabsTrigger({ value, children, className='' }:{ value:string; children:React.ReactNode; className?:string }){
  const ctx = React.useContext(Ctx)!; const active = ctx.value === value
  return <button onClick={()=>ctx.setValue(value)} className={`px-3 py-1 rounded-lg text-sm ${active? 'bg-slate-900 text-white' : 'text-slate-700 hover:bg-slate-100'} ${className}`}>{children}</button>
}
export function TabsContent({ value, children, className='' }:{ value:string; children:React.ReactNode; className?:string }){
  const ctx = React.useContext(Ctx)!; if (ctx.value !== value) return null
  return <div className={className}>{children}</div>
}
```

---

## 📄 `src/components/ui/select.tsx`

```tsx
import * as React from 'react'

type Option = { value: string; label: string }
const Ctx = React.createContext<{options:Option[]; setOptions:React.Dispatch<React.SetStateAction<Option[]>>; onChange?:(v:string)=>void}|null>(null)

export function Select({ onValueChange, children }:{ onValueChange?:(v:string)=>void; children:React.ReactNode }){
  const [options, setOptions] = React.useState<Option[]>([])
  return <Ctx.Provider value={{ options, setOptions, onChange:onValueChange }}>{children}</Ctx.Provider>
}
export function SelectTrigger({ children, className='' }:{ children:React.ReactNode; className?:string }){
  return <div className={`hidden ${className}`}>{children}</div> // trigger oculto, usamos native select
}
export function SelectValue({ placeholder }:{ placeholder?: string }){ return <span className="text-slate-500">{placeholder}</span> }
export function SelectContent({ children }:{ children:React.ReactNode }){ return <div className="hidden">{children}</div> }
export function SelectItem({ value, children }:{ value:string; children:React.ReactNode }){
  const ctx = React.useContext(Ctx)!; React.useEffect(()=>{ ctx.setOptions(prev => prev.find(o=>o.value===value)? prev : [...prev, { value, label: String(children) }]) },[])
  return null
}
export function NativeSelect(){
  const ctx = React.useContext(Ctx)!;
  return (
    <select className="w-full h-10 rounded-xl border border-slate-300 px-3 text-sm" onChange={(e)=>ctx.onChange?.(e.target.value)} defaultValue="">
      <option value="" disabled>Selecciona</option>
      {ctx.options.map(o => <option key={o.value} value={o.value}>{o.label}</option>)}
    </select>
  )
}
```

> ⚠️ En `ArthenLanding.tsx` usaremos `<NativeSelect />` justo debajo de cada `Select` para mostrar el selector nativo (compatibilidad rápida sin instalar nada extra).

---

## 📄 `src/ArthenLanding.tsx`

> Código de la landing (incluye hook de analítica). **Pega el contenido del canvas “Landing Arthen — React + Tailwind (v1 + Variantes)” actualizado**. Tras pegarlo, añade la línea `<NativeSelect />` dentro de cada `CardContent` donde usas `Select`.

Ejemplo de bloque ya adaptado (uno de los selects):

```tsx
<CardContent>
  <Select onValueChange={setHomeType}>
    <SelectTrigger className="bg-white"><SelectValue placeholder="Selecciona" /></SelectTrigger>
    <SelectContent>
      <SelectItem value="piso">Piso</SelectItem>
      <SelectItem value="casa">Casa</SelectItem>
      <SelectItem value="atico">Ático</SelectItem>
      <SelectItem value="unifamiliar">Unifamiliar</SelectItem>
    </SelectContent>
    {/* Mostrar selector nativo */}
    <NativeSelect />
  </Select>
</CardContent>
```

Haz lo mismo para el segundo `Select` (prioridad) y para los selects del modal de lead.

---

## 📄 `.github/workflows/ci.yml`

```yaml
name: CI
on:
  push: { branches: [ main ] }
  pull_request: { branches: [ main ] }
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: 'npm' }
      - run: npm ci
      - run: npm run typecheck
      - run: npm run build
      - uses: actions/upload-artifact@v4
        with: { name: dist, path: dist }
```

---

## 📄 `vercel.json`

```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "version": 2,
  "framework": "vite",
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "cleanUrls": true,
  "headers": [
    { "source": "/(.*)\\.(js|css)", "headers": [{ "key": "Cache-Control", "value": "public, max-age=31536000, immutable" }] },
    { "source": "/(.*)\\.(png|jpg|jpeg|gif|webp|avif|svg)", "headers": [{ "key": "Cache-Control", "value": "public, max-age=31536000, immutable" }] },
    { "source": "/catalog.json", "headers": [ { "key": "Cache-Control", "value": "public, max-age=300, must-revalidate" }, { "key": "Content-Type", "value": "application/json; charset=utf-8" } ] }
  ]
}
```

---

## ✅ Cómo crear el ZIP y desplegar

1. Crea la carpeta `arthen-landing/` con esta estructura.
2. Copia/pega **todos** los archivos anteriores.
3. Comprime la carpeta en un `.zip`.
4. Sube el ZIP a un repo de **GitHub** (vía web: *Add file → Upload files*).
5. Entra a **Vercel** → *New Project* → **Importa** el repo → **Deploy**.

Listo. Tendrás tu URL de prueba pública.

Si prefieres que te deje **todo el **``** ya adaptado con **`` en este mismo documento, me lo dices y lo pego íntegro aquí para que puedas copiarlo sin tocar nada. 👍



---

## 📄 `src/ArthenLanding.tsx` (completo con `NativeSelect` integrado)

```tsx
import React, { useEffect, useMemo, useState } from "react";
import { motion } from "framer-motion";
import { Users, Phone, ShoppingCart, Star } from "lucide-react";

import { Button } from "@/components/ui/button";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Dialog, DialogContent, DialogHeader, DialogTitle } from "@/components/ui/dialog";
import { Badge } from "@/components/ui/badge";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue, NativeSelect } from "@/components/ui/select";

// ---- Analytics helpers (GA4 + dataLayer) ----
declare global {
  interface Window { dataLayer?: any[]; gtag?: (...args: any[]) => void; }
}
const track = (event: string, params: Record<string, any> = {}) => {
  try { window.gtag?.("event", event, params); } catch {}
  try { (window.dataLayer = window.dataLayer || []).push({ event, ...params }); } catch {}
};

// Hook sencillo para scroll depth y eventos clave
function useAnalyticsTracking(opts?: { page?: string; thresholds?: number[] }) {
  const { page = "landing", thresholds = [25, 50, 75, 100] } = opts || {};
  useEffect(() => {
    const sent = new Set<number>();
    const onScroll = () => {
      const doc = document.documentElement;
      const pct = Math.min(100, Math.round(((window.scrollY || doc.scrollTop) / (doc.scrollHeight - window.innerHeight)) * 100));
      thresholds.forEach(t => { if (pct >= t && !sent.has(t)) { sent.add(t); track("scroll_depth", { page, percent: t }); } });
    };
    window.addEventListener("scroll", onScroll, { passive: true });
    onScroll();
    return () => window.removeEventListener("scroll", onScroll);
  }, [page, thresholds]);
  const beginCheckout = (p?: any) => track("begin_checkout", { page, ...p });
  const hoverCta = (p?: any) => track("hover_cta", { page, ...p });
  return { beginCheckout, hoverCta } as const;
}

// ---- Datos ----
const CATALOG_URL = "/catalog.json";
const DEFAULT_PRODUCTS = [
  { id: "p1", name: "ClimaSense A12", price: 1199, tag: "Más elegido", rating: 4.8, img: "https://images.unsplash.com/photo-1558002038-1055907df827?q=80&w=1600&auto=format&fit=crop" },
  { id: "p2", name: "EcoTherm Aqua 80L", price: 899, tag: "Top eficiencia", rating: 4.7, img: "https://images.unsplash.com/photo-1582719478250-c89cae4dc85b?q=80&w=1600&auto=format&fit=crop" },
  { id: "p3", name: "SilentBreeze S9", price: 1399, tag: "Silencioso", rating: 4.9, img: "https://images.unsplash.com/photo-1503454537195-1dcabb73ffb9?q=80&w=1600&auto=format&fit=crop" },
  { id: "p4", name: "DesignGlow LUX", price: 499, tag: "Diseño", rating: 4.6, img: "https://images.unsplash.com/photo-1493666438817-866a91353ca9?q=80&w=1600&auto=format&fit=crop" },
];

// ---- Utilidad animación ----
const fadeUp = (delay = 0) => ({ initial: { opacity: 0, y: 20 }, whileInView: { opacity: 1, y: 0 }, viewport: { once: true, amount: 0.3 }, transition: { duration: 0.6, delay } });

// ---- Componentes de layout ----
function TopBar() {
  return (
    <div className="w-full bg-[--bone] border-b border-slate-200">
      <div className="mx-auto max-w-7xl px-4 py-2 text-sm flex items-center justify-between">
        <div className="text-slate-600">Envío rápido y garantía oficial</div>
        <a href="#pro" className="text-slate-600 hover:text-slate-900 flex items-center gap-2">
          <Users className="h-4 w-4" /> ¿Eres instalador? <span className="underline">Condiciones Pro</span>
        </a>
      </div>
    </div>
  );
}

function Header({ onOpenLead, onBeginCheckout }: { onOpenLead: () => void; onBeginCheckout: () => void }) {
  return (
    <header className="sticky top-0 z-40 backdrop-blur bg-white/70 border-b">
      <div className="mx-auto max-w-7xl px-4 h-16 flex items-center justify-between">
        <div className="flex items-center gap-3">
          <div className="h-9 w-9 rounded-xl bg-slate-900 grid place-items-center text-white font-bold">A</div>
          <span className="font-semibold text-slate-800 tracking-tight">Arthen</span>
        </div>
        <nav className="hidden md:flex items-center gap-6 text-sm text-slate-700">
          <a href="#soluciones" className="hover:text-slate-900">Soluciones</a>
          <a href="#destacados" className="hover:text-slate-900">Destacados</a>
          <a href="#historias" className="hover:text-slate-900">Historias</a>
          <a href="#pro" className="hover:text-slate-900">Profesionales</a>
          <a href="#garantias" className="hover:text-slate-900">Garantías</a>
        </nav>
        <div className="flex items-center gap-2">
          <Button variant="ghost" className="hidden sm:flex gap-2" onClick={() => { track('open_lead', { location: 'header' }); onOpenLead(); }}>
            <Phone className="h-4 w-4" /> Habla con un asesor
          </Button>
          <Button className="bg-[--petrol] hover:bg-[#0c3e4b] text-white" onClick={onBeginCheckout}>
            <ShoppingCart className="h-4 w-4 mr-2" /> Comprar ahora
          </Button>
        </div>
      </div>
    </header>
  );
}

function Hero({ onHoverCta }: { onHoverCta: (cta: string) => void }) {
  return (
    <section className="relative h-[80vh] min-h-[560px] w-full overflow-hidden">
      <video className="absolute inset-0 h-full w-full object-cover" autoPlay muted loop playsInline poster="https://images.unsplash.com/photo-1505691723518-36a5ac3b2d95?q=80&w=1600&auto=format&fit=crop">
        <source src="https://cdn.coverr.co/videos/coverr-living-room-6839/1080p.mp4" type="video/mp4" />
      </video>
      <div className="absolute inset-0 bg-black/30" />
      <div className="relative z-10 mx-auto max-w-7xl h-full px-4 flex items-center">
        <motion.div {...fadeUp(0)} className="max-w-2xl text-white">
          <Badge className="mb-4 bg-white/10 backdrop-blur border border-white/20">Pago seguro · Garantía oficial · Ahorro energético</Badge>
          <h1 className="text-4xl md:text-5xl font-semibold tracking-tight leading-tight">Bienestar sostenible, al alcance de todos.</h1>
          <p className="mt-4 text-lg text-white/90">Tecnología, diseño y eficiencia para que tu hogar respire mejor.</p>
          <div className="mt-6 flex flex-col sm:flex-row gap-3">
            <a href="#selector">
              <Button size="lg" className="bg-[--petrol] hover:bg-[#0c3e4b] text-white" onMouseEnter={() => onHoverCta('encuentra')} onClick={() => track('click_cta_hero', { cta: 'encuentra' })}>Encuentra tu sistema</Button>
            </a>
            <a href="#soluciones">
              <Button size="lg" variant="secondary" className="backdrop-blur bg-white/90 hover:bg-white" onMouseEnter={() => onHoverCta('explora')} onClick={() => track('click_cta_hero', { cta: 'explora' })}>Explora soluciones</Button>
            </a>
          </div>
        </motion.div>
      </div>
    </section>
  );
}

function GuidedPicker({ products }: { products: typeof DEFAULT_PRODUCTS }) {
  const [homeType, setHomeType] = useState('');
  const [priority, setPriority] = useState('');

  const recommendations = useMemo(() => {
    if (!homeType || !priority) return [] as typeof products;
    return products.slice(0, 3);
  }, [homeType, priority, products]);

  useEffect(() => {
    if (recommendations.length) track('view_item_list', { list_id: 'guided_recs', items: recommendations.map(p => ({ item_id: p.id, item_name: p.name, price: p.price })) });
  }, [recommendations]);

  return (
    <section id="selector" className="bg-[--sage] py-14">
      <div className="mx-auto max-w-7xl px-4">
        <motion.div {...fadeUp(0)}>
          <h2 className="text-2xl md:text-3xl font-semibold text-slate-900 tracking-tight">Te ayudamos a decidir en 30 segundos</h2>
          <p className="mt-2 text-slate-600">Responde dos preguntas. Te mostramos 3 opciones recomendadas.</p>
        </motion.div>

        <div className="mt-6 grid md:grid-cols-3 gap-4">
          <Card>
            <CardHeader><CardTitle className="text-slate-800">Tipo de vivienda</CardTitle></CardHeader>
            <CardContent>
              <Select onValueChange={setHomeType}>
                <SelectTrigger className="bg-white"><SelectValue placeholder="Selecciona" /></SelectTrigger>
                <SelectContent>
                  <SelectItem value="piso">Piso</SelectItem>
                  <SelectItem value="casa">Casa</SelectItem>
                  <SelectItem value="atico">Ático</SelectItem>
                  <SelectItem value="unifamiliar">Unifamiliar</SelectItem>
                </SelectContent>
                {/* Selector nativo para MVP */}
                <NativeSelect />
              </Select>
            </CardContent>
          </Card>

          <Card>
            <CardHeader><CardTitle className="text-slate-800">¿Qué priorizas?</CardTitle></CardHeader>
            <CardContent>
              <Select onValueChange={setPriority}>
                <SelectTrigger className="bg-white"><SelectValue placeholder="Selecciona" /></SelectTrigger>
                <SelectContent>
                  <SelectItem value="ahorro">Ahorro</SelectItem>
                  <SelectItem value="silencio">Silencio</SelectItem>
                  <SelectItem value="diseno">Diseño</SelectItem>
                  <SelectItem value="rapidez">Rapidez de instalación</SelectItem>
                </SelectContent>
                {/* Selector nativo para MVP */}
                <NativeSelect />
              </Select>
            </CardContent>
          </Card>

          <Card className="border-dashed">
            <CardHeader><CardTitle className="text-slate-800">Resultado</CardTitle></CardHeader>
            <CardContent>
              {!homeType || !priority ? (
                <p className="text-slate-500">Completa las preguntas para ver recomendaciones.</p>
              ) : (
                <p className="text-slate-700">Mostrando las mejores opciones para <b>{homeType}</b> con prioridad <b>{priority}</b>.</p>
              )}
            </CardContent>
          </Card>
        </div>

        {recommendations.length > 0 && (
          <div className="mt-8 grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
            {recommendations.map((p, idx) => (
              <motion.div key={p.id} {...fadeUp(0.05 * idx)}>
                <Card className="overflow-hidden group">
                  <div className="h-48 w-full overflow-hidden">
                    <img src={p.img} alt={p.name} className="h-full w-full object-cover transition-transform duration-500 group-hover:scale-105" />
                  </div>
                  <CardContent className="p-4">
                    <div className="flex items-center justify-between">
                      <h3 className="font-semibold text-slate-800">{p.name}</h3>
                      <Badge className="bg-[#6E7F5B] text-white">Recomendado</Badge>
                    </div>
                    <div className="mt-2 flex items-center gap-2 text-sm text-slate-600">
                      <Star className="h-4 w-4 text-amber-500" /> {p.rating}
                    </div>
                    <div className="mt-3 flex items-center justify-between">
                      <span className="text-lg font-semibold text-slate-900">{p.price.toLocaleString("es-ES", { style: "currency", currency: "EUR" })}</span>
                      <Button className="bg-[--petrol] hover:bg-[#0c3e4b] text-white" onClick={() => track('add_to_cart', { item_id: p.id, item_name: p.name, price: p.price, list_id: 'guided_recs' })}>Añadir al carrito</Button>
                    </div>
                  </CardContent>
                </Card>
              </motion.div>
            ))}
          </div>
        )}
      </div>
    </section>
  );
}

function Highlights({ products }: { products: typeof DEFAULT_PRODUCTS }) {
  useEffect(() => { if (products?.length) track('view_item_list', { list_id: 'highlights', items: products.map(p => ({ item_id: p.id, item_name: p.name, price: p.price })) }); }, [products]);
  return (
    <section id="destacados" className="py-16 bg-[--bone]">
      <div className="mx-auto max-w-7xl px-4">
        <div className="flex items-end justify-between">
          <div>
            <h2 className="text-2xl md:text-3xl font-semibold text-slate-900 tracking-tight">Destacados</h2>
            <p className="mt-2 text-slate-600">Eficiencia, silencio y diseño para cada espacio.</p>
          </div>
          <div className="hidden sm:flex gap-2 text-slate-500 text-sm">Desliza →</div>
        </div>
        <div className="mt-6 overflow-x-auto no-scrollbar">
          <div className="grid grid-flow-col auto-cols-[minmax(280px,1fr)] gap-6">
            {products.map((p, idx) => (
              <motion.div key={p.id} {...fadeUp(0.03 * idx)}>
                <Card className="overflow-hidden h-full">
                  <div className="h-44">
                    <a href="#" onMouseEnter={() => track('hover_item', { list_id: 'highlights', item_id: p.id })} onClick={() => track('select_item', { item_id: p.id, item_name: p.name, list_id: 'highlights' })}>
                      <img src={p.img} alt={p.name} className="h-full w-full object-cover" />
                    </a>
                  </div>
                  <CardContent className="p-4">
                    <div className="flex items-center justify-between">
                      <h3 className="font-semibold text-slate-800">{p.name}</h3>
                      <Badge className="bg-[#6E7F5B] text-white">{p.tag}</Badge>
                    </div>
                    <div className="mt-2 flex items-center gap-2 text-sm text-slate-600">
                      <Star className="h-4 w-4 text-amber-500" /> {p.rating}
                    </div>
                    <div className="mt-3 flex items-center justify-between">
                      <span className="text-lg font-semibold text-slate-900">{p.price.toLocaleString("es-ES", { style: "currency", currency: "EUR" })}</span>
                      <Button className="bg-[--petrol] hover:bg-[#0c3e4b] text-white" onMouseEnter={() => track('hover_cta', { page: 'landing', cta: 'add_from_highlights', item_id: p.id })} onClick={() => track('add_to_cart', { item_id: p.id, item_name: p.name, price: p.price, list_id: 'highlights' })}>Añadir</Button>
                    </div>
                  </CardContent>
                </Card>
              </motion.div>
            ))}
          </div>
        </div>
      </div>
    </section>
  );
}

export default function ArthenLanding() {
  const [leadOpen, setLeadOpen] = useState(false);
  const [products, setProducts] = useState(DEFAULT_PRODUCTS);
  const { beginCheckout, hoverCta } = useAnalyticsTracking({ page: 'landing' });

  useEffect(() => {
    fetch(CATALOG_URL).then(r => (r.ok ? r.json() : Promise.reject())).then(d => { if (Array.isArray(d) && d.length) setProducts(d); }).catch(() => {});
  }, []);

  const style = { ["--bone" as any]: "#F8FAF9", ["--petrol" as any]: "#0F4C5C", ["--sage" as any]: "#E9F2EC" } as React.CSSProperties;

  return (
    <div style={style} className="bg-white text-slate-800 min-h-screen">
      <TopBar />
      <Header onOpenLead={() => setLeadOpen(true)} onBeginCheckout={() => beginCheckout()} />
      <Hero onHoverCta={(cta) => hoverCta({ cta, section: 'hero' })} />
      <GuidedPicker products={products} />
      <Highlights products={products} />

      {/* Modal de lead básico */}
      <Dialog open={leadOpen} onOpenChange={setLeadOpen}>
        <DialogContent>
          <DialogHeader><DialogTitle>Habla con un asesor</DialogTitle></DialogHeader>
          <div className="space-y-3">
            <div>
              <Label>Nombre</Label>
              <Input placeholder="Tu nombre" />
            </div>
            <div>
              <Label>Email o teléfono</Label>
              <Input placeholder="correo@ejemplo.com / +34…" />
            </div>
            <Button className="w-full" onClick={() => { track('lead_submit', { source: 'modal' }); setLeadOpen(false); }}>Enviar solicitud</Button>
          </div>
        </DialogContent>
      </Dialog>
    </div>
  );
}
```

