# Bio-Sync OS v1.2 — Guía de Despliegue en Vercel

## 1. Variables de Entorno en Vercel

En el dashboard de Vercel → Settings → Environment Variables, agregá:

```
NEXT_PUBLIC_SUPABASE_URL=https://TU-PROYECTO.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOi... (tu anon key)
```

---

## 2. Tabla en Supabase

Ejecutá este SQL en el Editor de Supabase (SQL Editor → New Query):

```sql
CREATE TABLE IF NOT EXISTS user_data (
  id           BIGSERIAL PRIMARY KEY,
  device_id    TEXT UNIQUE NOT NULL,
  biometrics   JSONB,
  meta_result  JSONB,
  habits_30d   JSONB,
  hrv_data     JSONB,
  feed_start_hour INTEGER DEFAULT 8,
  onboarding_done BOOLEAN DEFAULT FALSE,
  updated_at   TIMESTAMPTZ DEFAULT NOW()
);

-- Índice para búsqueda rápida por device_id
CREATE INDEX IF NOT EXISTS idx_user_data_device_id ON user_data (device_id);

-- RLS: habilitar Row Level Security (recomendado para producción)
ALTER TABLE user_data ENABLE ROW LEVEL SECURITY;

-- Política: cualquiera puede leer y escribir su propio device_id (sin auth)
CREATE POLICY "Public access by device_id"
  ON user_data FOR ALL
  USING (true)
  WITH CHECK (true);
```

> **Nota de seguridad:** La política abierta es válida para MVP/beta.
> Para producción con usuarios reales, integrar Supabase Auth y restringir por `auth.uid()`.

---

## 3. Carpeta `public/` — Iconos PWA

Copiá la imagen `bio_imagen.png` (logo oficial de Bio-Sync) y redimensionala en:

| Archivo               | Tamaño  | Carpeta destino       |
|-----------------------|---------|-----------------------|
| `icon-192.png`        | 192×192 | `public/icons/`       |
| `icon-512.png`        | 512×512 | `public/icons/`       |

**Herramienta rápida online:** https://realfavicongenerator.net
Subís el logo, genera todos los tamaños y descargás el pack.

Estructura final de `public/`:
```
public/
├── manifest.json          ← (el archivo generado)
├── icons/
│   ├── icon-192.png
│   └── icon-512.png
└── favicon.ico            ← opcional
```

---

## 4. Tags en `index.html` (Next.js: `_document.js` o `layout.tsx`)

Agregá en el `<head>`:

```html
<!-- PWA Manifest -->
<link rel="manifest" href="/manifest.json" />

<!-- iOS Support -->
<meta name="apple-mobile-web-app-capable" content="yes" />
<meta name="apple-mobile-web-app-status-bar-style" content="black" />
<meta name="apple-mobile-web-app-title" content="Bio-Sync OS" />
<link rel="apple-touch-icon" href="/icons/icon-192.png" />

<!-- Theme -->
<meta name="theme-color" content="#000000" />
<meta name="background-color" content="#000000" />

<!-- Viewport para móvil -->
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
```

---

## 5. Dependencias npm

```bash
npm install @supabase/supabase-js
```

---

## 6. Estructura de Archivos del Proyecto

```
src/
├── App.jsx              ← componente principal (reemplaza el anterior)
├── supabaseClient.js    ← cliente Supabase + helpers
public/
├── manifest.json
├── icons/
│   ├── icon-192.png
│   └── icon-512.png
```

---

## 7. Checklist de Lanzamiento

- [ ] Variables de entorno configuradas en Vercel
- [ ] Tabla `user_data` creada en Supabase
- [ ] Iconos 192px y 512px en `public/icons/`
- [ ] `manifest.json` en `public/`
- [ ] Tags PWA en `index.html` o `_document.js`
- [ ] Deploy en Vercel y test de instalación desde Chrome mobile
