Let me read your README first to understand the UI designs you mentioned.Now I have a thorough understanding of your UI design system. Let me plan the full architecture and give you all the code.

---

## 📁 Full Folder Structure

```
.
├── .gitignore
├── .env.local                          ← NEW (you fill in your secrets)
├── AGENTS.md
├── CLAUDE.md
├── README.md
├── next.config.ts                      ← UPDATED
├── package.json                        ← UPDATED
├── postcss.config.mjs
├── tsconfig.json
├── eslint.config.mjs
├── next-env.d.ts
├── public/
│   └── (existing files)
└── app/
    ├── favicon.ico
    ├── globals.css                     ← UPDATED
    ├── layout.tsx                      ← UPDATED
    ├── page.tsx                        ← UPDATED (login page)
    ├── drive/
    │   └── page.tsx                    ← NEW (main drive page)
    └── api/
        ├── auth/
        │   └── route.ts               ← NEW (login verification)
        ├── telegram/
        │   ├── upload/
        │   │   └── route.ts           ← NEW (upload file to Telegram)
        │   ├── files/
        │   │   └── route.ts           ← NEW (list all files)
        │   ├── delete/
        │   │   └── route.ts           ← NEW (delete file)
        │   └── rename/
        │       └── route.ts           ← NEW (rename/move file)
lib/
├── ease.ts                             ← NEW (from your design)
├── utils.ts                            ← NEW (from your design)
├── telegram.ts                         ← NEW (Telegram API client)
├── storage.ts                          ← NEW (metadata store using JSON)
└── hooks/
    └── use-hover-capable.ts            ← NEW (from your design)
components/
├── file-upload.tsx                     ← NEW (from your design, extended)
├── file-explorer.tsx                   ← NEW (iOS-style file manager)
├── login-form.tsx                      ← NEW (fixed ID + Google Auth)
├── drive-layout.tsx                    ← NEW (2-section layout)
├── cancel-list.tsx                     ← NEW (blocked/oversized files)
└── popover-morph.tsx                   ← NEW (from your design)
```

---

## 🔧 `package.json` — UPDATED

```json
{
  "name": "tg-softower",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint"
  },
  "dependencies": {
    "next": "15.3.3",
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "lucide-react": "^0.523.0",
    "motion": "^12.19.2",
    "clsx": "^2.1.1",
    "tailwind-merge": "^3.3.1",
    "otpauth": "^9.4.0",
    "jose": "^6.0.10",
    "cookies-next": "^5.1.2",
    "uuid": "^11.1.0"
  },
  "devDependencies": {
    "@types/node": "^20",
    "@types/react": "^19",
    "@types/react-dom": "^19",
    "@types/uuid": "^10.0.0",
    "typescript": "^5",
    "tailwindcss": "^4",
    "@tailwindcss/postcss": "^4",
    "eslint": "^9",
    "eslint-config-next": "15.3.3"
  }
}
```

---

## 🔐 `.env.local` — CREATE THIS FILE (fill in your values)

```env
# Telegram
TELEGRAM_BOT_TOKEN=your_bot_token_here
TELEGRAM_CHANNEL_1=-1001234567890
TELEGRAM_CHANNEL_2=-1001234567891
TELEGRAM_CHANNEL_3=-1001234567892
TELEGRAM_CHANNEL_4=-1001234567893

# Auth - Fixed user ID
AUTH_USER_ID=250919

# Google Authenticator - your TOTP secret (base32 encoded)
# Generate one at: https://it-tools.tech/otp-generator  or use the setup flow in /drive
TOTP_SECRET=JBSWY3DPEHPK3PXP

# JWT signing secret (random string, min 32 chars)
JWT_SECRET=your_very_long_random_secret_string_here_min_32_chars

# Base URL
NEXT_PUBLIC_BASE_URL=http://localhost:3000
```

---

## 📄 `lib/ease.ts` — NEW

```typescript
// Shared motion tokens
export const EASE_OUT = [0.16, 1, 0.3, 1] as const;
export const EASE_IN_OUT = [0.77, 0, 0.175, 1] as const;
export const EASE_DRAWER = [0.32, 0.72, 0, 1] as const;

export const EASE_OUT_CSS = "cubic-bezier(0.16, 1, 0.3, 1)";

export const SPRING_PRESS = {
  type: "spring",
  stiffness: 500,
  damping: 30,
  mass: 0.6,
} as const;

export const SPRING_SWAP = {
  type: "spring",
  stiffness: 460,
  damping: 30,
  mass: 0.55,
} as const;

export const SPRING_PANEL = {
  type: "spring",
  stiffness: 420,
  damping: 40,
  mass: 0.5,
} as const;

export const SPRING_LAYOUT = {
  type: "spring",
  stiffness: 360,
  damping: 32,
  mass: 0.6,
} as const;

export const SPRING_MOUSE = {
  stiffness: 200,
  damping: 15,
  mass: 0.3,
} as const;
```

---

## 📄 `lib/utils.ts` — NEW

```typescript
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}

export function formatBytes(bytes: number): string {
  if (!Number.isFinite(bytes) || bytes <= 0) return "0 B";
  const units = ["B", "KB", "MB", "GB", "TB"];
  const exponent = Math.min(
    Math.floor(Math.log(bytes) / Math.log(1024)),
    units.length - 1
  );
  const value = bytes / 1024 ** exponent;
  return `${value >= 10 || exponent === 0 ? value.toFixed(0) : value.toFixed(1)} ${units[exponent]}`;
}

export const MAX_FILE_SIZE = 2 * 1024 * 1024 * 1024; // 2 GB
```

---

## 📄 `lib/hooks/use-hover-capable.ts` — NEW

```typescript
"use client";

import { useEffect, useState } from "react";

export function useHoverCapable() {
  const [canHover, setCanHover] = useState(false);

  useEffect(() => {
    if (typeof window === "undefined" || !window.matchMedia) return;
    const mq = window.matchMedia("(hover: hover) and (pointer: fine)");
    const update = () => setCanHover(mq.matches);
    update();
    mq.addEventListener?.("change", update);
    return () => mq.removeEventListener?.("change", update);
  }, []);

  return canHover;
}
```

---

## 📄 `lib/storage.ts` — NEW (metadata store for file index)

```typescript
import fs from "fs";
import path from "path";

export type TelegramFile = {
  id: string;              // uuid
  name: string;
  originalName: string;
  size: number;
  type: string;
  messageId: number;       // Telegram message id
  channelId: string;       // which channel it's in
  fileId: string;          // Telegram file_id for download
  folderId: string | null; // null = root
  createdAt: string;       // ISO date
  mimeType: string;
};

export type TelegramFolder = {
  id: string;
  name: string;
  parentId: string | null;
  createdAt: string;
};

export type StorageData = {
  files: TelegramFile[];
  folders: TelegramFolder[];
};

const DATA_FILE = path.join(process.cwd(), "data", "storage.json");

function ensureDataDir() {
  const dir = path.dirname(DATA_FILE);
  if (!fs.existsSync(dir)) {
    fs.mkdirSync(dir, { recursive: true });
  }
}

export function readStorage(): StorageData {
  ensureDataDir();
  if (!fs.existsSync(DATA_FILE)) {
    return { files: [], folders: [] };
  }
  try {
    const raw = fs.readFileSync(DATA_FILE, "utf-8");
    return JSON.parse(raw) as StorageData;
  } catch {
    return { files: [], folders: [] };
  }
}

export function writeStorage(data: StorageData): void {
  ensureDataDir();
  fs.writeFileSync(DATA_FILE, JSON.stringify(data, null, 2), "utf-8");
}

export function addFile(file: TelegramFile): void {
  const data = readStorage();
  data.files.push(file);
  writeStorage(data);
}

export function removeFile(id: string): void {
  const data = readStorage();
  data.files = data.files.filter((f) => f.id !== id);
  writeStorage(data);
}

export function updateFile(id: string, patch: Partial<TelegramFile>): void {
  const data = readStorage();
  data.files = data.files.map((f) => (f.id === id ? { ...f, ...patch } : f));
  writeStorage(data);
}

export function addFolder(folder: TelegramFolder): void {
  const data = readStorage();
  data.folders.push(folder);
  writeStorage(data);
}

export function removeFolder(id: string): void {
  const data = readStorage();
  data.folders = data.folders.filter((f) => f.id !== id);
  // Also remove all files in this folder
  data.files = data.files.filter((f) => f.folderId !== id);
  writeStorage(data);
}

export function updateFolder(id: string, patch: Partial<TelegramFolder>): void {
  const data = readStorage();
  data.folders = data.folders.map((f) =>
    f.id === id ? { ...f, ...patch } : f
  );
  writeStorage(data);
}
```

---

## 📄 `lib/telegram.ts` — NEW (Telegram Bot API client)

```typescript
const BOT_TOKEN = process.env.TELEGRAM_BOT_TOKEN!;
const CHANNELS = [
  process.env.TELEGRAM_CHANNEL_1!,
  process.env.TELEGRAM_CHANNEL_2!,
  process.env.TELEGRAM_CHANNEL_3!,
  process.env.TELEGRAM_CHANNEL_4!,
].filter(Boolean);

const BASE_URL = `https://api.telegram.org/bot${BOT_TOKEN}`;

let channelIndex = 0;

export function getNextChannel(): string {
  const channel = CHANNELS[channelIndex % CHANNELS.length];
  channelIndex++;
  return channel;
}

export async function sendDocument(
  channelId: string,
  fileBuffer: Buffer,
  fileName: string,
  caption: string = ""
): Promise<{ message_id: number; document: { file_id: string; file_size: number } }> {
  const formData = new FormData();
  formData.append("chat_id", channelId);
  formData.append("caption", caption);

  const blob = new Blob([fileBuffer], { type: "application/octet-stream" });
  formData.append("document", blob, fileName);

  const res = await fetch(`${BASE_URL}/sendDocument`, {
    method: "POST",
    body: formData,
  });

  if (!res.ok) {
    const err = await res.text();
    throw new Error(`Telegram sendDocument failed: ${err}`);
  }

  const json = await res.json();
  return json.result;
}

export async function deleteMessage(
  channelId: string,
  messageId: number
): Promise<void> {
  const res = await fetch(`${BASE_URL}/deleteMessage`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ chat_id: channelId, message_id: messageId }),
  });

  if (!res.ok) {
    const err = await res.text();
    throw new Error(`Telegram deleteMessage failed: ${err}`);
  }
}

export async function getFileLink(fileId: string): Promise<string> {
  const res = await fetch(`${BASE_URL}/getFile?file_id=${fileId}`);
  if (!res.ok) throw new Error("Failed to get file info");
  const json = await res.json();
  const filePath = json.result.file_path;
  return `https://api.telegram.org/file/bot${BOT_TOKEN}/${filePath}`;
}
```

---

## 📄 `app/api/auth/route.ts` — NEW

```typescript
import { NextRequest, NextResponse } from "next/server";
import * as OTPAuth from "otpauth";
import { SignJWT } from "jose";

const USER_ID = process.env.AUTH_USER_ID!;
const TOTP_SECRET = process.env.TOTP_SECRET!;
const JWT_SECRET = new TextEncoder().encode(process.env.JWT_SECRET!);

export async function POST(req: NextRequest) {
  const { userId, totpCode } = await req.json();

  if (userId !== USER_ID) {
    return NextResponse.json({ error: "Invalid user ID" }, { status: 401 });
  }

  const totp = new OTPAuth.TOTP({
    secret: OTPAuth.Secret.fromBase32(TOTP_SECRET),
    algorithm: "SHA1",
    digits: 6,
    period: 30,
  });

  const delta = totp.validate({ token: totpCode, window: 1 });
  if (delta === null) {
    return NextResponse.json({ error: "Invalid authentication code" }, { status: 401 });
  }

  // Issue JWT valid for 24 hours
  const token = await new SignJWT({ userId })
    .setProtectedHeader({ alg: "HS256" })
    .setIssuedAt()
    .setExpirationTime("24h")
    .sign(JWT_SECRET);

  const response = NextResponse.json({ success: true });
  response.cookies.set("auth_token", token, {
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "lax",
    maxAge: 60 * 60 * 24, // 24 hours
    path: "/",
  });

  return response;
}

export async function DELETE() {
  const response = NextResponse.json({ success: true });
  response.cookies.delete("auth_token");
  return response;
}
```

---

## 📄 `app/api/telegram/upload/route.ts` — NEW

```typescript
import { NextRequest, NextResponse } from "next/server";
import { jwtVerify } from "jose";
import { sendDocument, getNextChannel } from "@/lib/telegram";
import { addFile } from "@/lib/storage";
import { v4 as uuidv4 } from "uuid";

const JWT_SECRET = new TextEncoder().encode(process.env.JWT_SECRET!);
const MAX_SIZE = 2 * 1024 * 1024 * 1024; // 2 GB

async function verifyAuth(req: NextRequest) {
  const token = req.cookies.get("auth_token")?.value;
  if (!token) throw new Error("Unauthorized");
  await jwtVerify(token, JWT_SECRET);
}

export async function POST(req: NextRequest) {
  try {
    await verifyAuth(req);
  } catch {
    return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  }

  try {
    const formData = await req.formData();
    const file = formData.get("file") as File | null;
    const folderId = formData.get("folderId") as string | null;

    if (!file) {
      return NextResponse.json({ error: "No file provided" }, { status: 400 });
    }

    if (file.size > MAX_SIZE) {
      return NextResponse.json(
        { error: `File exceeds 2 GB limit: ${file.name}` },
        { status: 413 }
      );
    }

    const channelId = getNextChannel();
    const arrayBuffer = await file.arrayBuffer();
    const buffer = Buffer.from(arrayBuffer);

    const result = await sendDocument(channelId, buffer, file.name, `📁 ${file.name}`);

    const telegramFile = {
      id: uuidv4(),
      name: file.name,
      originalName: file.name,
      size: file.size,
      type: file.type || "application/octet-stream",
      messageId: result.message_id,
      channelId,
      fileId: result.document.file_id,
      folderId: folderId || null,
      createdAt: new Date().toISOString(),
      mimeType: file.type || "application/octet-stream",
    };

    addFile(telegramFile);

    return NextResponse.json({ success: true, file: telegramFile });
  } catch (error) {
    console.error("Upload error:", error);
    return NextResponse.json(
      { error: error instanceof Error ? error.message : "Upload failed" },
      { status: 500 }
    );
  }
}
```

---

## 📄 `app/api/telegram/files/route.ts` — NEW

```typescript
import { NextRequest, NextResponse } from "next/server";
import { jwtVerify } from "jose";
import { readStorage, addFolder, removeFolder, updateFolder } from "@/lib/storage";
import { v4 as uuidv4 } from "uuid";

const JWT_SECRET = new TextEncoder().encode(process.env.JWT_SECRET!);

async function verifyAuth(req: NextRequest) {
  const token = req.cookies.get("auth_token")?.value;
  if (!token) throw new Error("Unauthorized");
  await jwtVerify(token, JWT_SECRET);
}

// GET - list all files and folders
export async function GET(req: NextRequest) {
  try {
    await verifyAuth(req);
  } catch {
    return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  }

  const data = readStorage();
  return NextResponse.json(data);
}

// POST - create folder
export async function POST(req: NextRequest) {
  try {
    await verifyAuth(req);
  } catch {
    return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  }

  const { name, parentId } = await req.json();

  const folder = {
    id: uuidv4(),
    name,
    parentId: parentId || null,
    createdAt: new Date().toISOString(),
  };

  addFolder(folder);
  return NextResponse.json({ success: true, folder });
}

// PATCH - rename folder
export async function PATCH(req: NextRequest) {
  try {
    await verifyAuth(req);
  } catch {
    return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  }

  const { id, name, parentId } = await req.json();
  updateFolder(id, { name, ...(parentId !== undefined ? { parentId } : {}) });
  return NextResponse.json({ success: true });
}

// DELETE - delete folder
export async function DELETE(req: NextRequest) {
  try {
    await verifyAuth(req);
  } catch {
    return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  }

  const { id } = await req.json();
  removeFolder(id);
  return NextResponse.json({ success: true });
}
```

---

## 📄 `app/api/telegram/delete/route.ts` — NEW

```typescript
import { NextRequest, NextResponse } from "next/server";
import { jwtVerify } from "jose";
import { removeFile, readStorage } from "@/lib/storage";
import { deleteMessage } from "@/lib/telegram";

const JWT_SECRET = new TextEncoder().encode(process.env.JWT_SECRET!);

async function verifyAuth(req: NextRequest) {
  const token = req.cookies.get("auth_token")?.value;
  if (!token) throw new Error("Unauthorized");
  await jwtVerify(token, JWT_SECRET);
}

export async function DELETE(req: NextRequest) {
  try {
    await verifyAuth(req);
  } catch {
    return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  }

  const { id } = await req.json();
  const data = readStorage();
  const file = data.files.find((f) => f.id === id);

  if (!file) {
    return NextResponse.json({ error: "File not found" }, { status: 404 });
  }

  try {
    await deleteMessage(file.channelId, file.messageId);
  } catch (e) {
    console.warn("Could not delete from Telegram:", e);
  }

  removeFile(id);
  return NextResponse.json({ success: true });
}
```

---

## 📄 `app/api/telegram/rename/route.ts` — NEW

```typescript
import { NextRequest, NextResponse } from "next/server";
import { jwtVerify } from "jose";
import { updateFile } from "@/lib/storage";

const JWT_SECRET = new TextEncoder().encode(process.env.JWT_SECRET!);

async function verifyAuth(req: NextRequest) {
  const token = req.cookies.get("auth_token")?.value;
  if (!token) throw new Error("Unauthorized");
  await jwtVerify(token, JWT_SECRET);
}

export async function PATCH(req: NextRequest) {
  try {
    await verifyAuth(req);
  } catch {
    return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  }

  const { id, name, folderId } = await req.json();
  updateFile(id, {
    ...(name !== undefined ? { name } : {}),
    ...(folderId !== undefined ? { folderId } : {}),
  });

  return NextResponse.json({ success: true });
}
```

---

## 📄 `app/globals.css` — UPDATED

```css
@import "tailwindcss";

:root {
  --background: #ffffff;
  --foreground: #0a0a0a;
  --card: #ffffff;
  --card-foreground: #0a0a0a;
  --popover: #ffffff;
  --popover-foreground: #0a0a0a;
  --primary: #0a0a0a;
  --primary-foreground: #fafafa;
  --secondary: #f4f4f5;
  --secondary-foreground: #0a0a0a;
  --muted: #f4f4f5;
  --muted-foreground: #71717a;
  --accent: #f4f4f5;
  --accent-foreground: #0a0a0a;
  --destructive: #ef4444;
  --destructive-foreground: #fafafa;
  --border: #e4e4e7;
  --input: #e4e4e7;
  --ring: #0a0a0a;
  --radius: 0.5rem;
}

@media (prefers-color-scheme: dark) {
  :root {
    --background: #0a0a0a;
    --foreground: #fafafa;
    --card: #0a0a0a;
    --card-foreground: #fafafa;
    --popover: #0a0a0a;
    --popover-foreground: #fafafa;
    --primary: #fafafa;
    --primary-foreground: #0a0a0a;
    --secondary: #27272a;
    --secondary-foreground: #fafafa;
    --muted: #27272a;
    --muted-foreground: #a1a1aa;
    --accent: #27272a;
    --accent-foreground: #fafafa;
    --destructive: #7f1d1d;
    --destructive-foreground: #fafafa;
    --border: #27272a;
    --input: #27272a;
    --ring: #d4d4d8;
  }
}

* {
  border-color: var(--border);
  box-sizing: border-box;
}

body {
  background: var(--background);
  color: var(--foreground);
  font-family: -apple-system, BlinkMacSystemFont, "SF Pro Display", "Segoe UI", sans-serif;
  -webkit-font-smoothing: antialiased;
}

/* Scrollbar */
::-webkit-scrollbar { width: 6px; height: 6px; }
::-webkit-scrollbar-track { background: transparent; }
::-webkit-scrollbar-thumb { background: var(--border); border-radius: 3px; }
::-webkit-scrollbar-thumb:hover { background: var(--muted-foreground); }
```

---

## 📄 `app/layout.tsx` — UPDATED

```tsx
import type { Metadata } from "next";
import "./globals.css";

export const metadata: Metadata = {
  title: "SoFTower Drive",
  description: "Telegram-powered cloud storage",
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en" suppressHydrationWarning>
      <body className="min-h-screen bg-background text-foreground antialiased">
        {children}
      </body>
    </html>
  );
}
```

---

## 📄 `components/login-form.tsx` — NEW

```tsx
"use client";

import { useState } from "react";
import { motion, AnimatePresence } from "motion/react";
import { Lock, Shield, Eye, EyeOff, LogIn, CheckCircle2, AlertCircle } from "lucide-react";
import { cn } from "@/lib/utils";
import { SPRING_PANEL, EASE_OUT } from "@/lib/ease";

interface LoginFormProps {
  onSuccess: () => void;
}

export function LoginForm({ onSuccess }: LoginFormProps) {
  const [userId, setUserId] = useState("");
  const [totpCode, setTotpCode] = useState("");
  const [showId, setShowId] = useState(false);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const [step, setStep] = useState<"id" | "totp">("id");

  const handleIdSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    if (!userId.trim()) return;
    setStep("totp");
    setError(null);
  };

  const handleTotpSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!totpCode.trim() || totpCode.length !== 6) return;
    setLoading(true);
    setError(null);

    try {
      const res = await fetch("/api/auth", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ userId, totpCode }),
      });

      const data = await res.json();
      if (!res.ok) {
        setError(data.error || "Authentication failed");
        setLoading(false);
        return;
      }

      onSuccess();
    } catch {
      setError("Network error. Please try again.");
      setLoading(false);
    }
  };

  return (
    <div className="flex min-h-screen items-center justify-center bg-background p-4">
      <motion.div
        initial={{ opacity: 0, y: 24, scale: 0.97 }}
        animate={{ opacity: 1, y: 0, scale: 1 }}
        transition={SPRING_PANEL}
        className="w-full max-w-sm"
      >
        {/* Logo / Header */}
        <div className="mb-8 text-center">
          <div className="mx-auto mb-4 flex h-16 w-16 items-center justify-center rounded-2xl bg-primary text-primary-foreground">
            <Shield className="h-8 w-8" />
          </div>
          <h1 className="text-2xl font-bold tracking-tight text-foreground">SoFTower Drive</h1>
          <p className="mt-1 text-sm text-muted-foreground">
            {step === "id" ? "Enter your user ID to continue" : "Enter your Google Authenticator code"}
          </p>
        </div>

        {/* Step indicator */}
        <div className="mb-6 flex items-center gap-2">
          <div className={cn(
            "flex h-6 w-6 items-center justify-center rounded-full text-xs font-medium transition-colors",
            step === "id" ? "bg-primary text-primary-foreground" : "bg-emerald-500 text-white"
          )}>
            {step === "totp" ? <CheckCircle2 className="h-3.5 w-3.5" /> : "1"}
          </div>
          <div className={cn("h-px flex-1 transition-colors", step === "totp" ? "bg-emerald-500" : "bg-border")} />
          <div className={cn(
            "flex h-6 w-6 items-center justify-center rounded-full text-xs font-medium transition-colors",
            step === "totp" ? "bg-primary text-primary-foreground" : "bg-muted text-muted-foreground"
          )}>
            2
          </div>
        </div>

        {/* Forms */}
        <AnimatePresence mode="wait">
          {step === "id" ? (
            <motion.form
              key="id-form"
              initial={{ opacity: 0, x: -20 }}
              animate={{ opacity: 1, x: 0 }}
              exit={{ opacity: 0, x: -20 }}
              transition={{ duration: 0.2, ease: EASE_OUT }}
              onSubmit={handleIdSubmit}
              className="space-y-4"
            >
              <div>
                <label className="mb-1.5 block text-sm font-medium text-foreground">
                  User ID
                </label>
                <div className="relative">
                  <Lock className="absolute left-3 top-1/2 h-4 w-4 -translate-y-1/2 text-muted-foreground" />
                  <input
                    type={showId ? "text" : "password"}
                    value={userId}
                    onChange={(e) => setUserId(e.target.value)}
                    placeholder="Enter your user ID"
                    className="w-full rounded-xl border border-border bg-background py-3 pl-9 pr-10 text-sm text-foreground placeholder:text-muted-foreground focus:outline-none focus:ring-2 focus:ring-ring"
                    autoFocus
                  />
                  <button
                    type="button"
                    onClick={() => setShowId(!showId)}
                    className="absolute right-3 top-1/2 -translate-y-1/2 text-muted-foreground hover:text-foreground"
                  >
                    {showId ? <EyeOff className="h-4 w-4" /> : <Eye className="h-4 w-4" />}
                  </button>
                </div>
              </div>

              <button
                type="submit"
                disabled={!userId.trim()}
                className="flex w-full items-center justify-center gap-2 rounded-xl bg-primary py-3 text-sm font-medium text-primary-foreground transition-opacity disabled:opacity-50"
              >
                Continue
              </button>
            </motion.form>
          ) : (
            <motion.form
              key="totp-form"
              initial={{ opacity: 0, x: 20 }}
              animate={{ opacity: 1, x: 0 }}
              exit={{ opacity: 0, x: 20 }}
              transition={{ duration: 0.2, ease: EASE_OUT }}
              onSubmit={handleTotpSubmit}
              className="space-y-4"
            >
              <div>
                <label className="mb-1.5 block text-sm font-medium text-foreground">
                  6-digit authentication code
                </label>
                <input
                  type="text"
                  inputMode="numeric"
                  maxLength={6}
                  value={totpCode}
                  onChange={(e) => setTotpCode(e.target.value.replace(/\D/g, ""))}
                  placeholder="000000"
                  className="w-full rounded-xl border border-border bg-background py-3 px-4 text-center text-2xl font-mono tracking-[0.5em] text-foreground placeholder:text-muted-foreground focus:outline-none focus:ring-2 focus:ring-ring"
                  autoFocus
                />
                <p className="mt-1.5 text-xs text-muted-foreground">
                  Open Google Authenticator and enter the 6-digit code for SoFTower Drive
                </p>
              </div>

              {error && (
                <motion.div
                  initial={{ opacity: 0, y: -8 }}
                  animate={{ opacity: 1, y: 0 }}
                  className="flex items-center gap-2 rounded-xl bg-destructive/10 px-3 py-2.5 text-sm text-destructive"
                >
                  <AlertCircle className="h-4 w-4 shrink-0" />
                  {error}
                </motion.div>
              )}

              <div className="flex gap-2">
                <button
                  type="button"
                  onClick={() => { setStep("id"); setError(null); }}
                  className="flex-1 rounded-xl border border-border py-3 text-sm font-medium text-foreground transition-colors hover:bg-muted"
                >
                  Back
                </button>
                <button
                  type="submit"
                  disabled={totpCode.length !== 6 || loading}
                  className="flex flex-1 items-center justify-center gap-2 rounded-xl bg-primary py-3 text-sm font-medium text-primary-foreground transition-opacity disabled:opacity-50"
                >
                  {loading ? (
                    <div className="h-4 w-4 animate-spin rounded-full border-2 border-primary-foreground border-t-transparent" />
                  ) : (
                    <>
                      <LogIn className="h-4 w-4" />
                      Sign In
                    </>
                  )}
                </button>
              </div>
            </motion.form>
          )}
        </AnimatePresence>

        {/* Setup instructions */}
        <details className="mt-6">
          <summary className="cursor-pointer text-xs text-muted-foreground hover:text-foreground">
            How to set up Google Authenticator →
          </summary>
          <div className="mt-3 rounded-xl border border-border bg-muted/50 p-4 text-xs text-muted-foreground space-y-2">
            <p><strong className="text-foreground">1.</strong> Install Google Authenticator on your phone (iOS / Android)</p>
            <p><strong className="text-foreground">2.</strong> Open the app → tap <strong>+</strong> → <strong>Enter a setup key</strong></p>
            <p><strong className="text-foreground">3.</strong> Account name: <code className="rounded bg-border px-1 py-0.5 text-foreground">SoFTower Drive</code></p>
            <p><strong className="text-foreground">4.</strong> Key: copy your <code className="rounded bg-border px-1 py-0.5 text-foreground">TOTP_SECRET</code> from <code>.env.local</code></p>
            <p><strong className="text-foreground">5.</strong> Type: <strong>Time-based</strong> → tap Add</p>
            <p className="pt-1 border-t border-border">Your user ID is set in <code className="rounded bg-border px-1 py-0.5 text-foreground">AUTH_USER_ID</code> in <code>.env.local</code></p>
          </div>
        </details>
      </motion.div>
    </div>
  );
}
```

---

## 📄 `components/cancel-list.tsx` — NEW

```tsx
"use client";

import { AnimatePresence, motion } from "motion/react";
import { AlertTriangle, X } from "lucide-react";
import { cn, formatBytes } from "@/lib/utils";
import { EASE_OUT } from "@/lib/ease";

export type CancelledFile = {
  id: string;
  name: string;
  size: number;
  reason: string;
};

interface CancelListProps {
  items: CancelledFile[];
  onDismiss: (id: string) => void;
  onClearAll: () => void;
  className?: string;
}

export function CancelList({ items, onDismiss, onClearAll, className }: CancelListProps) {
  if (items.length === 0) return null;

  return (
    <div className={cn("space-y-2", className)}>
      <div className="flex items-center justify-between">
        <div className="flex items-center gap-1.5">
          <AlertTriangle className="h-4 w-4 text-amber-500" />
          <span className="text-sm font-medium text-foreground">
            Cancelled ({items.length})
          </span>
        </div>
        <button
          onClick={onClearAll}
          className="text-xs text-muted-foreground hover:text-foreground transition-colors"
        >
          Clear all
        </button>
      </div>

      <AnimatePresence initial={false}>
        {items.map((item) => (
          <motion.div
            key={item.id}
            initial={{ opacity: 0, height: 0, marginTop: 0 }}
            animate={{ opacity: 1, height: "auto", marginTop: 8 }}
            exit={{ opacity: 0, height: 0, marginTop: 0 }}
            transition={{ duration: 0.22, ease: EASE_OUT }}
            className="overflow-hidden"
          >
            <div className="flex items-center gap-3 rounded-2xl border border-amber-200 bg-amber-50 p-3 dark:border-amber-900/40 dark:bg-amber-900/10">
              <div className="grid h-9 w-9 shrink-0 place-items-center rounded-xl bg-amber-100 dark:bg-amber-900/30">
                <AlertTriangle className="h-4 w-4 text-amber-600 dark:text-amber-400" />
              </div>
              <div className="min-w-0 flex-1">
                <p className="truncate text-sm font-medium text-foreground">{item.name}</p>
                <p className="mt-0.5 text-xs text-amber-700 dark:text-amber-400">
                  {item.reason} · {formatBytes(item.size)}
                </p>
              </div>
              <button
                onClick={() => onDismiss(item.id)}
                className="shrink-0 grid h-7 w-7 place-items-center rounded-full text-amber-600 hover:bg-amber-100 dark:hover:bg-amber-900/30 transition-colors"
              >
                <X className="h-3.5 w-3.5" />
              </button>
            </div>
          </motion.div>
        ))}
      </AnimatePresence>
    </div>
  );
}
```

---

## 📄 `components/file-upload.tsx` — NEW (your design + Telegram integration)

```tsx
"use client";

import {
  AlertCircle, CheckCircle2, FileArchive, FileAudio, FileCode2,
  FileIcon, FileImage, FileSpreadsheet, FileText, FileVideo,
  Loader2, RotateCcw, UploadCloud, X, FolderUp,
} from "lucide-react";
import { AnimatePresence, motion, useReducedMotion } from "motion/react";
import { useCallback, useId, useRef, useState } from "react";
import { EASE_OUT } from "@/lib/ease";
import { cn, formatBytes, MAX_FILE_SIZE } from "@/lib/utils";
import { CancelList, CancelledFile } from "./cancel-list";

export type FileUploadStatus = "queued" | "uploading" | "success" | "error";

export type FileUploadItem = {
  id: string;
  name: string;
  size: number;
  type?: string;
  progress?: number;
  status?: FileUploadStatus;
  error?: string;
  file?: File;
};

const ROW_TRANSITION = { duration: 0.22, ease: EASE_OUT } as const;
const FAST_TRANSITION = { duration: 0.16, ease: EASE_OUT } as const;

const STATUS_TONE: Record<FileUploadStatus, string> = {
  queued: "text-muted-foreground",
  uploading: "text-foreground",
  success: "text-emerald-600 dark:text-emerald-400",
  error: "text-destructive",
};

function clampProgress(value: number | undefined, status: FileUploadStatus) {
  if (status === "success") return 100;
  if (value === undefined || Number.isNaN(value)) return 0;
  return Math.max(0, Math.min(100, value));
}

function fileKind(item: FileUploadItem) {
  const ext = item.name.includes(".") ? item.name.split(".").pop() : undefined;
  if (ext) return ext.toUpperCase();
  if (item.type) return item.type.split("/").pop()?.toUpperCase();
  return "FILE";
}

function getFileIcon(item: FileUploadItem) {
  const ext = item.name.includes(".") ? item.name.split(".").pop()?.toLowerCase() : undefined;
  const type = item.type ?? "";
  if (type.startsWith("image/")) return FileImage;
  if (type.startsWith("video/")) return FileVideo;
  if (type.startsWith("audio/")) return FileAudio;
  if (type.includes("zip") || type.includes("compressed") || ["zip","rar","7z","tar","gz"].includes(ext ?? "")) return FileArchive;
  if (type.includes("spreadsheet") || type.includes("excel") || ["csv","xls","xlsx"].includes(ext ?? "")) return FileSpreadsheet;
  if (type.includes("pdf") || type.startsWith("text/") || ["pdf","doc","docx","md","txt"].includes(ext ?? "")) return FileText;
  if (["css","html","js","jsx","json","mdx","ts","tsx","xml","yaml","yml"].includes(ext ?? "")) return FileCode2;
  return FileIcon;
}

function StatusIcon({ status, reduce }: { status: FileUploadStatus; reduce: boolean }) {
  return (
    <AnimatePresence mode="wait" initial={false}>
      <motion.span
        key={status}
        initial={reduce ? { opacity: 0 } : { opacity: 0, transform: "translateY(4px)" }}
        animate={{ opacity: 1, transform: "translateY(0px)" }}
        exit={reduce ? { opacity: 0 } : { opacity: 0, transform: "translateY(-4px)" }}
        transition={FAST_TRANSITION}
        className={cn("grid h-6 w-6 place-items-center", STATUS_TONE[status])}
      >
        {status === "success" ? <CheckCircle2 className="h-4 w-4" />
          : status === "error" ? <AlertCircle className="h-4 w-4" />
          : status === "uploading" ? <Loader2 className={cn("h-4 w-4 animate-spin", reduce && "animate-none")} />
          : <FileIcon className="h-4 w-4" />}
      </motion.span>
    </AnimatePresence>
  );
}

function FileUploadRow({
  item,
  onRemove,
  onRetry,
}: {
  item: FileUploadItem;
  onRemove: (item: FileUploadItem) => void;
  onRetry: (item: FileUploadItem) => void;
}) {
  const reduce = useReducedMotion() ?? false;
  const status = item.status ?? "queued";
  const progress = clampProgress(item.progress, status);
  const progressRatio = progress / 100;
  const showProgress = status === "uploading" || status === "success";
  const LeadingIcon = getFileIcon(item);

  return (
    <motion.li
      layout={!reduce}
      initial={reduce ? { opacity: 0 } : { opacity: 0, transform: "translateY(8px)" }}
      animate={{ opacity: 1, transform: "translateY(0px)" }}
      exit={reduce ? { opacity: 0 } : { opacity: 0, transform: "translateY(-6px)" }}
      transition={ROW_TRANSITION}
      className="relative overflow-hidden rounded-2xl border border-border bg-background p-3"
    >
      <div className="flex items-center gap-3">
        <div className="grid h-11 w-11 shrink-0 place-items-center rounded-xl bg-muted text-muted-foreground">
          <LeadingIcon className="h-5 w-5" />
        </div>
        <div className="min-w-0 flex-1">
          <div className="flex items-start justify-between gap-3">
            <div className="min-w-0">
              <p className="truncate text-sm font-medium text-foreground">{item.name}</p>
              <p className="mt-0.5 text-xs text-muted-foreground">
                {fileKind(item)} · {formatBytes(item.size)}
                {status === "error" && item.error ? ` · ${item.error}` : null}
              </p>
            </div>
            <div className="flex shrink-0 items-center gap-1">
              <StatusIcon status={status} reduce={reduce} />
              {status === "error" ? (
                <button
                  type="button"
                  onClick={() => onRetry(item)}
                  className="grid h-7 w-7 place-items-center rounded-full text-muted-foreground hover:bg-muted hover:text-foreground active:scale-95 transition-colors duration-150"
                >
                  <RotateCcw className="h-3.5 w-3.5" />
                </button>
              ) : null}
              <button
                type="button"
                onClick={() => onRemove(item)}
                className="grid h-7 w-7 place-items-center rounded-full text-muted-foreground hover:bg-muted hover:text-foreground active:scale-95 transition-colors duration-150"
              >
                <X className="h-3.5 w-3.5" />
              </button>
            </div>
          </div>
          {showProgress ? (
            <div className="mt-3 h-1.5 overflow-hidden rounded-full bg-muted">
              <motion.div
                className={cn("h-full rounded-full", status === "success" ? "bg-emerald-500" : "bg-foreground")}
                style={{ transformOrigin: "left", transform: reduce ? `scaleX(${progressRatio})` : undefined }}
                initial={false}
                animate={reduce ? undefined : { transform: `scaleX(${progressRatio})` }}
                transition={{ duration: 0.28, ease: EASE_OUT }}
              />
            </div>
          ) : null}
        </div>
      </div>
    </motion.li>
  );
}

interface FileUploadSectionProps {
  currentFolderId: string | null;
  onUploadComplete: () => void;
}

export function FileUploadSection({ currentFolderId, onUploadComplete }: FileUploadSectionProps) {
  const inputId = useId();
  const inputRef = useRef<HTMLInputElement>(null);
  const dragDepthRef = useRef(0);
  const reduce = useReducedMotion() ?? false;
  const [items, setItems] = useState<FileUploadItem[]>([]);
  const [cancelled, setCancelled] = useState<CancelledFile[]>([]);
  const [dragging, setDragging] = useState(false);

  const validateFile = (file: File): string | null => {
    if (file.size > MAX_FILE_SIZE) {
      return "Exceeds 2 GB limit";
    }
    return null;
  };

  const addFiles = useCallback(async (incomingFiles: File[]) => {
    const valid: FileUploadItem[] = [];
    const blocked: CancelledFile[] = [];

    for (let i = 0; i < incomingFiles.length; i++) {
      const file = incomingFiles[i];
      const error = validateFile(file);
      if (error) {
        blocked.push({
          id: `cancel-${Date.now()}-${i}`,
          name: file.name,
          size: file.size,
          reason: error,
        });
      } else {
        valid.push({
          id: `${Date.now()}-${i}-${file.name}`,
          name: file.name,
          size: file.size,
          type: file.type,
          progress: 0,
          status: "uploading",
          file,
        });
      }
    }

    if (blocked.length > 0) {
      setCancelled((prev) => [...prev, ...blocked]);
    }

    if (valid.length === 0) return;

    setItems((prev) => [...prev, ...valid]);

    // Upload each file
    for (const item of valid) {
      uploadFile(item);
    }
  }, [currentFolderId]);

  const uploadFile = async (item: FileUploadItem) => {
    if (!item.file) return;

    // Simulate progress
    const progressInterval = setInterval(() => {
      setItems((prev) =>
        prev.map((i) =>
          i.id === item.id && i.status === "uploading"
            ? { ...i, progress: Math.min((i.progress ?? 0) + Math.random() * 15, 85) }
            : i
        )
      );
    }, 300);

    try {
      const formData = new FormData();
      formData.append("file", item.file);
      if (currentFolderId) formData.append("folderId", currentFolderId);

      const res = await fetch("/api/telegram/upload", {
        method: "POST",
        body: formData,
      });

      clearInterval(progressInterval);

      if (!res.ok) {
        const err = await res.json();
        throw new Error(err.error || "Upload failed");
      }

      setItems((prev) =>
        prev.map((i) =>
          i.id === item.id ? { ...i, progress: 100, status: "success" } : i
        )
      );
      onUploadComplete();

      // Remove success items after 3s
      setTimeout(() => {
        setItems((prev) => prev.filter((i) => i.id !== item.id));
      }, 3000);
    } catch (err) {
      clearInterval(progressInterval);
      setItems((prev) =>
        prev.map((i) =>
          i.id === item.id
            ? { ...i, status: "error", error: err instanceof Error ? err.message : "Failed" }
            : i
        )
      );
    }
  };

  const handleFolderDrop = async (entry: FileSystemEntry, parentFiles: File[]) => {
    if (entry.isFile) {
      const fileEntry = entry as FileSystemFileEntry;
      await new Promise<void>((resolve) => {
        fileEntry.file((file) => {
          parentFiles.push(file);
          resolve();
        });
      });
    } else if (entry.isDirectory) {
      const dirEntry = entry as FileSystemDirectoryEntry;
      const reader = dirEntry.createReader();
      await new Promise<void>((resolve) => {
        reader.readEntries(async (entries) => {
          for (const e of entries) {
            await handleFolderDrop(e, parentFiles);
          }
          resolve();
        });
      });
    }
  };

  const handleDrop = async (event: React.DragEvent<HTMLButtonElement>) => {
    event.preventDefault();
    dragDepthRef.current = 0;
    setDragging(false);

    const items = event.dataTransfer.items;
    const files: File[] = [];
    const oversized: CancelledFile[] = [];

    if (items) {
      for (let i = 0; i < items.length; i++) {
        const entry = items[i].webkitGetAsEntry?.();
        if (entry?.isDirectory) {
          // Scan folder for files
          const folderFiles: File[] = [];
          await handleFolderDrop(entry, folderFiles);
          // Check for oversized files inside
          const tooBig = folderFiles.filter((f) => f.size > MAX_FILE_SIZE);
          if (tooBig.length > 0) {
            for (const f of tooBig) {
              oversized.push({
                id: `cancel-${Date.now()}-${f.name}`,
                name: `${entry.name}/${f.name}`,
                size: f.size,
                reason: "File inside folder exceeds 2 GB",
              });
            }
            // Still add files under 2GB from folder
            files.push(...folderFiles.filter((f) => f.size <= MAX_FILE_SIZE));
          } else {
            files.push(...folderFiles);
          }
        } else if (entry?.isFile) {
          const file = event.dataTransfer.files[i];
          if (file) files.push(file);
        }
      }
    }

    if (oversized.length > 0) {
      setCancelled((prev) => [...prev, ...oversized]);
    }

    if (files.length > 0) {
      addFiles(files);
    }
  };

  const removeItem = (item: FileUploadItem) => {
    setItems((prev) => prev.filter((i) => i.id !== item.id));
  };

  const retryItem = (item: FileUploadItem) => {
    setItems((prev) =>
      prev.map((i) =>
        i.id === item.id ? { ...i, error: undefined, progress: 0, status: "uploading" } : i
      )
    );
    uploadFile({ ...item, status: "uploading", progress: 0, error: undefined });
  };

  return (
    <div className="space-y-4">
      <input
        ref={inputRef}
        id={inputId}
        type="file"
        multiple
        tabIndex={-1}
        className="sr-only"
        onChange={(e) => {
          addFiles(Array.from(e.currentTarget.files ?? []));
          e.currentTarget.value = "";
        }}
      />

      <button
        type="button"
        data-dragging={dragging}
        onClick={() => inputRef.current?.click()}
        onDragEnter={(e) => {
          e.preventDefault();
          dragDepthRef.current += 1;
          setDragging(true);
        }}
        onDragOver={(e) => {
          e.preventDefault();
          e.dataTransfer.dropEffect = "copy";
        }}
        onDragLeave={(e) => {
          e.preventDefault();
          dragDepthRef.current = Math.max(0, dragDepthRef.current - 1);
          if (dragDepthRef.current === 0) setDragging(false);
        }}
        onDrop={handleDrop}
        className={cn(
          "group relative flex w-full overflow-hidden rounded-3xl border border-dashed border-border bg-background outline-none",
          "transition-[border-color,transform] duration-200 active:scale-[0.99]",
          "hover:border-foreground/40 focus-visible:ring-2 focus-visible:ring-ring",
          "data-[dragging=true]:border-foreground data-[dragging=true]:bg-muted/30",
          "min-h-40 flex-col items-center justify-center gap-3 p-7 text-center"
        )}
      >
        <motion.span
          aria-hidden="true"
          className="grid h-16 w-16 shrink-0 place-items-center rounded-[1.35rem] border border-border bg-muted text-foreground"
          animate={reduce ? undefined : { transform: dragging ? "translateY(-4px)" : "translateY(0px)" }}
          transition={FAST_TRANSITION}
        >
          {dragging ? <FolderUp className="h-7 w-7" /> : <UploadCloud className="h-7 w-7" />}
        </motion.span>
        <span className="max-w-xs">
          <span className="block text-base font-semibold text-foreground">
            {dragging ? "Drop to upload" : "Drop files or folders here"}
          </span>
          <span className="mt-1 block text-xs leading-5 text-muted-foreground">
            Supports all file types · Max 2 GB per file · Folders are scanned automatically
          </span>
        </span>
        <span className="shrink-0 rounded-full border border-border px-4 py-2 text-xs font-medium text-foreground transition-colors duration-150 group-hover:bg-muted mt-1">
          Browse
        </span>
      </button>

      <div className="space-y-2">
        <AnimatePresence initial={false}>
          {items.map((item) => (
            <FileUploadRow
              key={item.id}
              item={item}
              onRemove={removeItem}
              onRetry={retryItem}
            />
          ))}
        </AnimatePresence>
      </div>

      <CancelList
        items={cancelled}
        onDismiss={(id) => setCancelled((prev) => prev.filter((c) => c.id !== id))}
        onClearAll={() => setCancelled([])}
      />
    </div>
  );
}
```

---

## 📄 `components/file-explorer.tsx` — NEW (iOS-style file manager)

```tsx
"use client";

import { useCallback, useEffect, useRef, useState } from "react";
import { AnimatePresence, motion } from "motion/react";
import {
  Folder, FileText, FileImage, FileVideo, FileAudio, FileArchive,
  FileSpreadsheet, FileCode2, FileIcon, MoreHorizontal, Download,
  Trash2, Edit2, Copy, FolderInput, ChevronRight, Plus, Search,
  Grid3X3, List, Home, ArrowLeft,
} from "lucide-react";
import { cn, formatBytes } from "@/lib/utils";
import { SPRING_PANEL, EASE_OUT } from "@/lib/ease";
import type { TelegramFile, TelegramFolder } from "@/lib/storage";

type ViewMode = "grid" | "list";

function getFileIcon(file: TelegramFile) {
  const ext = file.name.split(".").pop()?.toLowerCase() ?? "";
  const type = file.mimeType ?? "";
  if (type.startsWith("image/")) return FileImage;
  if (type.startsWith("video/")) return FileVideo;
  if (type.startsWith("audio/")) return FileAudio;
  if (["zip","rar","7z","tar","gz"].includes(ext)) return FileArchive;
  if (["csv","xls","xlsx"].includes(ext)) return FileSpreadsheet;
  if (["pdf","doc","docx","md","txt"].includes(ext)) return FileText;
  if (["css","html","js","jsx","json","ts","tsx","xml","yaml","yml"].includes(ext)) return FileCode2;
  return FileIcon;
}

function getFileColor(file: TelegramFile): string {
  const type = file.mimeType ?? "";
  if (type.startsWith("image/")) return "text-purple-500";
  if (type.startsWith("video/")) return "text-red-500";
  if (type.startsWith("audio/")) return "text-pink-500";
  if (type.includes("pdf")) return "text-orange-500";
  if (type.includes("spreadsheet") || type.includes("excel")) return "text-green-600";
  return "text-blue-500";
}

interface ContextMenuProps {
  x: number;
  y: number;
  onClose: () => void;
  onRename: () => void;
  onDelete: () => void;
  onCopy: () => void;
  onMove: () => void;
  onDownload?: () => void;
  isFolder?: boolean;
}

function ContextMenu({ x, y, onClose, onRename, onDelete, onCopy, onMove, onDownload, isFolder }: ContextMenuProps) {
  const ref = useRef<HTMLDivElement>(null);

  useEffect(() => {
    const handler = (e: MouseEvent) => {
      if (ref.current && !ref.current.contains(e.target as Node)) onClose();
    };
    window.addEventListener("mousedown", handler);
    return () => window.removeEventListener("mousedown", handler);
  }, [onClose]);

  const items = [
    !isFolder && onDownload ? { icon: Download, label: "Download", action: onDownload, color: "" } : null,
    { icon: Edit2, label: "Rename", action: onRename, color: "" },
    { icon: Copy, label: "Copy to…", action: onCopy, color: "" },
    { icon: FolderInput, label: "Move to…", action: onMove, color: "" },
    { icon: Trash2, label: "Delete", action: onDelete, color: "text-destructive" },
  ].filter(Boolean) as { icon: React.ElementType; label: string; action: () => void; color: string }[];

  return (
    <motion.div
      ref={ref}
      initial={{ opacity: 0, scale: 0.95 }}
      animate={{ opacity: 1, scale: 1 }}
      exit={{ opacity: 0, scale: 0.95 }}
      transition={{ duration: 0.12, ease: EASE_OUT }}
      style={{ position: "fixed", left: x, top: y, zIndex: 50 }}
      className="min-w-[180px] overflow-hidden rounded-2xl border border-border bg-background shadow-xl"
    >
      {items.map(({ icon: Icon, label, action, color }) => (
        <button
          key={label}
          onClick={() => { action(); onClose(); }}
          className={cn(
            "flex w-full items-center gap-3 px-4 py-2.5 text-sm transition-colors hover:bg-muted",
            color || "text-foreground"
          )}
        >
          <Icon className="h-4 w-4 shrink-0" />
          {label}
        </button>
      ))}
    </motion.div>
  );
}

interface RenameModalProps {
  name: string;
  onConfirm: (name: string) => void;
  onCancel: () => void;
}

function RenameModal({ name, onConfirm, onCancel }: RenameModalProps) {
  const [value, setValue] = useState(name);

  return (
    <div className="fixed inset-0 z-50 flex items-center justify-center bg-black/40 p-4 backdrop-blur-sm">
      <motion.div
        initial={{ opacity: 0, scale: 0.95, y: 16 }}
        animate={{ opacity: 1, scale: 1, y: 0 }}
        exit={{ opacity: 0, scale: 0.95, y: 16 }}
        transition={SPRING_PANEL}
        className="w-full max-w-sm rounded-3xl border border-border bg-background p-6 shadow-2xl"
      >
        <h3 className="mb-4 text-base font-semibold text-foreground">Rename</h3>
        <input
          type="text"
          value={value}
          onChange={(e) => setValue(e.target.value)}
          onKeyDown={(e) => {
            if (e.key === "Enter" && value.trim()) onConfirm(value.trim());
            if (e.key === "Escape") onCancel();
          }}
          className="w-full rounded-xl border border-border bg-muted px-4 py-2.5 text-sm text-foreground focus:outline-none focus:ring-2 focus:ring-ring"
          autoFocus
          selectAllOnFocus
        />
        <div className="mt-4 flex gap-2">
          <button onClick={onCancel} className="flex-1 rounded-xl border border-border py-2.5 text-sm font-medium text-foreground hover:bg-muted transition-colors">
            Cancel
          </button>
          <button
            onClick={() => value.trim() && onConfirm(value.trim())}
            disabled={!value.trim() || value === name}
            className="flex-1 rounded-xl bg-primary py-2.5 text-sm font-medium text-primary-foreground transition-opacity disabled:opacity-50"
          >
            Rename
          </button>
        </div>
      </motion.div>
    </div>
  );
}

interface FolderPickerProps {
  folders: TelegramFolder[];
  currentFolderId: string | null;
  title: string;
  onSelect: (folderId: string | null) => void;
  onCancel: () => void;
}

function FolderPicker({ folders, currentFolderId, title, onSelect, onCancel }: FolderPickerProps) {
  return (
    <div className="fixed inset-0 z-50 flex items-center justify-center bg-black/40 p-4 backdrop-blur-sm">
      <motion.div
        initial={{ opacity: 0, scale: 0.95, y: 16 }}
        animate={{ opacity: 1, scale: 1, y: 0 }}
        exit={{ opacity: 0, scale: 0.95, y: 16 }}
        transition={SPRING_PANEL}
        className="w-full max-w-sm rounded-3xl border border-border bg-background p-6 shadow-2xl"
      >
        <h3 className="mb-4 text-base font-semibold text-foreground">{title}</h3>
        <div className="max-h-60 space-y-1 overflow-y-auto">
          <button
            onClick={() => onSelect(null)}
            className={cn(
              "flex w-full items-center gap-3 rounded-xl px-3 py-2.5 text-sm transition-colors hover:bg-muted",
              currentFolderId === null ? "bg-muted font-medium" : ""
            )}
          >
            <Home className="h-4 w-4 text-muted-foreground" />
            Root (My Drive)
          </button>
          {folders.map((f) => (
            <button
              key={f.id}
              onClick={() => onSelect(f.id)}
              className={cn(
                "flex w-full items-center gap-3 rounded-xl px-3 py-2.5 text-sm transition-colors hover:bg-muted",
                currentFolderId === f.id ? "bg-muted font-medium" : ""
              )}
            >
              <Folder className="h-4 w-4 text-amber-500" />
              {f.name}
            </button>
          ))}
        </div>
        <div className="mt-4 flex gap-2">
          <button onClick={onCancel} className="flex-1 rounded-xl border border-border py-2.5 text-sm font-medium text-foreground hover:bg-muted transition-colors">
            Cancel
          </button>
        </div>
      </motion.div>
    </div>
  );
}

interface FileExplorerProps {
  refreshTrigger: number;
  onFolderChange: (folderId: string | null) => void;
}

export function FileExplorer({ refreshTrigger, onFolderChange }: FileExplorerProps) {
  const [files, setFiles] = useState<TelegramFile[]>([]);
  const [folders, setFolders] = useState<TelegramFolder[]>([]);
  const [currentFolderId, setCurrentFolderId] = useState<string | null>(null);
  const [breadcrumbs, setBreadcrumbs] = useState<{ id: string | null; name: string }[]>([{ id: null, name: "My Drive" }]);
  const [viewMode, setViewMode] = useState<ViewMode>("grid");
  const [search, setSearch] = useState("");
  const [loading, setLoading] = useState(true);
  const [contextMenu, setContextMenu] = useState<{
    x: number; y: number;
    item: TelegramFile | TelegramFolder;
    type: "file" | "folder";
  } | null>(null);
  const [renaming, setRenaming] = useState<{ id: string; name: string; type: "file" | "folder" } | null>(null);
  const [picker, setPicker] = useState<{ itemId: string; type: "file" | "folder"; action: "copy" | "move" } | null>(null);
  const [newFolderMode, setNewFolderMode] = useState(false);
  const [newFolderName, setNewFolderName] = useState("");

  const fetchData = useCallback(async () => {
    setLoading(true);
    try {
      const res = await fetch("/api/telegram/files");
      const data = await res.json();
      setFiles(data.files ?? []);
      setFolders(data.folders ?? []);
    } finally {
      setLoading(false);
    }
  }, []);

  useEffect(() => { fetchData(); }, [fetchData, refreshTrigger]);

  const navigateToFolder = (folderId: string | null, folderName: string) => {
    setCurrentFolderId(folderId);
    onFolderChange(folderId);
    if (folderId === null) {
      setBreadcrumbs([{ id: null, name: "My Drive" }]);
    } else {
      setBreadcrumbs((prev) => {
        const idx = prev.findIndex((b) => b.id === folderId);
        if (idx >= 0) return prev.slice(0, idx + 1);
        return [...prev, { id: folderId, name: folderName }];
      });
    }
  };

  const currentFiles = files.filter((f) => f.folderId === currentFolderId &&
    (!search || f.name.toLowerCase().includes(search.toLowerCase()))
  );
  const currentFolders = folders.filter((f) => f.parentId === currentFolderId &&
    (!search || f.name.toLowerCase().includes(search.toLowerCase()))
  );

  const handleContextMenu = (e: React.MouseEvent, item: TelegramFile | TelegramFolder, type: "file" | "folder") => {
    e.preventDefault();
    setContextMenu({ x: e.clientX, y: e.clientY, item, type });
  };

  const handleDelete = async (id: string, type: "file" | "folder") => {
    if (type === "file") {
      await fetch("/api/telegram/delete", {
        method: "DELETE",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ id }),
      });
    } else {
      await fetch("/api/telegram/files", {
        method: "DELETE",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ id }),
      });
    }
    fetchData();
  };

  const handleRename = async (id: string, name: string, type: "file" | "folder") => {
    if (type === "file") {
      await fetch("/api/telegram/rename", {
        method: "PATCH",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ id, name }),
      });
    } else {
      await fetch("/api/telegram/files", {
        method: "PATCH",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ id, name }),
      });
    }
    setRenaming(null);
    fetchData();
  };

  const handleMove = async (itemId: string, targetFolderId: string | null, type: "file" | "folder") => {
    if (type === "file") {
      await fetch("/api/telegram/rename", {
        method: "PATCH",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ id: itemId, folderId: targetFolderId }),
      });
    } else {
      await fetch("/api/telegram/files", {
        method: "PATCH",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ id: itemId, parentId: targetFolderId }),
      });
    }
    setPicker(null);
    fetchData();
  };

  const handleCreateFolder = async () => {
    if (!newFolderName.trim()) return;
    await fetch("/api/telegram/files", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ name: newFolderName.trim(), parentId: currentFolderId }),
    });
    setNewFolderMode(false);
    setNewFolderName("");
    fetchData();
  };

  const handleDownload = async (file: TelegramFile) => {
    const res = await fetch(`/api/telegram/files?download=${file.id}`);
    // open in new tab for now — full streaming download requires a separate route
    window.open(`/api/telegram/download?id=${file.id}`, "_blank");
  };

  const isEmpty = currentFiles.length === 0 && currentFolders.length === 0;

  return (
    <div className="flex h-full flex-col">
      {/* Toolbar */}
      <div className="flex items-center gap-2 border-b border-border px-4 py-3">
        {/* Breadcrumbs */}
        <div className="flex min-w-0 flex-1 items-center gap-1 overflow-x-auto">
          {breadcrumbs.map((crumb, i) => (
            <span key={crumb.id ?? "root"} className="flex items-center gap-1 shrink-0">
              {i > 0 && <ChevronRight className="h-3.5 w-3.5 text-muted-foreground" />}
              <button
                onClick={() => navigateToFolder(crumb.id, crumb.name)}
                className={cn(
                  "text-sm transition-colors hover:text-foreground",
                  i === breadcrumbs.length - 1 ? "font-medium text-foreground" : "text-muted-foreground"
                )}
              >
                {crumb.id === null ? <Home className="h-4 w-4" /> : crumb.name}
              </button>
            </span>
          ))}
        </div>

        {/* Actions */}
        <div className="flex items-center gap-1.5">
          <button
            onClick={() => setNewFolderMode(true)}
            className="flex items-center gap-1.5 rounded-xl border border-border px-3 py-1.5 text-xs font-medium text-foreground hover:bg-muted transition-colors"
          >
            <Plus className="h-3.5 w-3.5" />
            New Folder
          </button>
          <button
            onClick={() => setViewMode(viewMode === "grid" ? "list" : "grid")}
            className="grid h-8 w-8 place-items-center rounded-xl border border-border text-muted-foreground hover:bg-muted hover:text-foreground transition-colors"
          >
            {viewMode === "grid" ? <List className="h-4 w-4" /> : <Grid3X3 className="h-4 w-4" />}
          </button>
        </div>
      </div>

      {/* Search */}
      <div className="px-4 py-2 border-b border-border">
        <div className="relative">
          <Search className="absolute left-3 top-1/2 h-4 w-4 -translate-y-1/2 text-muted-foreground" />
          <input
            type="text"
            value={search}
            onChange={(e) => setSearch(e.target.value)}
            placeholder="Search files and folders…"
            className="w-full rounded-xl border border-border bg-muted py-2 pl-9 pr-4 text-sm text-foreground placeholder:text-muted-foreground focus:outline-none focus:ring-2 focus:ring-ring"
          />
        </div>
      </div>

      {/* New folder input */}
      <AnimatePresence>
        {newFolderMode && (
          <motion.div
            initial={{ height: 0, opacity: 0 }}
            animate={{ height: "auto", opacity: 1 }}
            exit={{ height: 0, opacity: 0 }}
            transition={{ duration: 0.2, ease: EASE_OUT }}
            className="overflow-hidden border-b border-border px-4"
          >
            <div className="flex items-center gap-2 py-3">
              <Folder className="h-5 w-5 text-amber-500 shrink-0" />
              <input
                type="text"
                value={newFolderName}
                onChange={(e) => setNewFolderName(e.target.value)}
                onKeyDown={(e) => {
                  if (e.key === "Enter") handleCreateFolder();
                  if (e.key === "Escape") { setNewFolderMode(false); setNewFolderName(""); }
                }}
                placeholder="Folder name"
                className="flex-1 rounded-lg border border-border bg-background px-3 py-1.5 text-sm text-foreground focus:outline-none focus:ring-2 focus:ring-ring"
                autoFocus
              />
              <button onClick={handleCreateFolder} disabled={!newFolderName.trim()} className="rounded-lg bg-primary px-3 py-1.5 text-xs font-medium text-primary-foreground disabled:opacity-50">
                Create
              </button>
              <button onClick={() => { setNewFolderMode(false); setNewFolderName(""); }} className="rounded-lg border border-border px-3 py-1.5 text-xs font-medium text-foreground hover:bg-muted">
                Cancel
              </button>
            </div>
          </motion.div>
        )}
      </AnimatePresence>

      {/* Content */}
      <div className="flex-1 overflow-y-auto p-4">
        {loading ? (
          <div className="flex h-40 items-center justify-center">
            <div className="h-6 w-6 animate-spin rounded-full border-2 border-border border-t-foreground" />
          </div>
        ) : isEmpty ? (
          <div className="flex h-60 flex-col items-center justify-center gap-3 text-center">
            <div className="grid h-16 w-16 place-items-center rounded-2xl bg-muted text-muted-foreground">
              <Folder className="h-8 w-8" />
            </div>
            <div>
              <p className="text-sm font-medium text-foreground">This folder is empty</p>
              <p className="mt-1 text-xs text-muted-foreground">Upload files or create a folder to get started</p>
            </div>
          </div>
        ) : viewMode === "grid" ? (
          <div className="grid grid-cols-2 gap-3 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5">
            {currentFolders.map((folder) => (
              <motion.div
                key={folder.id}
                initial={{ opacity: 0, scale: 0.95 }}
                animate={{ opacity: 1, scale: 1 }}
                layout
                onContextMenu={(e) => handleContextMenu(e, folder, "folder")}
                onDoubleClick={() => navigateToFolder(folder.id, folder.name)}
                className="group cursor-pointer select-none rounded-2xl border border-border bg-background p-3 transition-colors hover:bg-muted active:scale-95"
              >
                <div className="mb-2 grid h-12 w-12 place-items-center rounded-xl bg-amber-50 dark:bg-amber-900/20">
                  <Folder className="h-7 w-7 text-amber-500" />
                </div>
                <p className="truncate text-xs font-medium text-foreground">{folder.name}</p>
                <p className="mt-0.5 text-[10px] text-muted-foreground">Folder</p>
                <button
                  onClick={(e) => { e.stopPropagation(); handleContextMenu(e, folder, "folder"); }}
                  className="absolute right-2 top-2 grid h-6 w-6 place-items-center rounded-full opacity-0 transition-opacity group-hover:opacity-100 hover:bg-muted"
                >
                  <MoreHorizontal className="h-3.5 w-3.5" />
                </button>
              </motion.div>
            ))}
            {currentFiles.map((file) => {
              const Icon = getFileIcon(file);
              return (
                <motion.div
                  key={file.id}
                  initial={{ opacity: 0, scale: 0.95 }}
                  animate={{ opacity: 1, scale: 1 }}
                  layout
                  onContextMenu={(e) => handleContextMenu(e, file, "file")}
                  className="group relative cursor-pointer select-none rounded-2xl border border-border bg-background p-3 transition-colors hover:bg-muted"
                >
                  <div className={cn("mb-2 grid h-12 w-12 place-items-center rounded-xl bg-muted", getFileColor(file))}>
                    <Icon className="h-7 w-7" />
                  </div>
                  <p className="truncate text-xs font-medium text-foreground">{file.name}</p>
                  <p className="mt-0.5 text-[10px] text-muted-foreground">{formatBytes(file.size)}</p>
                  <button
                    onClick={(e) => { e.stopPropagation(); handleContextMenu(e, file, "file"); }}
                    className="absolute right-2 top-2 grid h-6 w-6 place-items-center rounded-full opacity-0 transition-opacity group-hover:opacity-100 hover:bg-muted"
                  >
                    <MoreHorizontal className="h-3.5 w-3.5" />
                  </button>
                </motion.div>
              );
            })}
          </div>
        ) : (
          /* List view */
          <div className="space-y-1">
            {currentFolders.map((folder) => (
              <motion.div
                key={folder.id}
                initial={{ opacity: 0 }}
                animate={{ opacity: 1 }}
                layout
                onContextMenu={(e) => handleContextMenu(e, folder, "folder")}
                onDoubleClick={() => navigateToFolder(folder.id, folder.name)}
                className="group flex cursor-pointer select-none items-center gap-3 rounded-xl px-3 py-2.5 transition-colors hover:bg-muted"
              >
                <Folder className="h-5 w-5 shrink-0 text-amber-500" />
                <span className="min-w-0 flex-1 truncate text-sm font-medium text-foreground">{folder.name}</span>
                <span className="text-xs text-muted-foreground">Folder</span>
                <ChevronRight className="h-4 w-4 text-muted-foreground" />
              </motion.div>
            ))}
            {currentFiles.map((file) => {
              const Icon = getFileIcon(file);
              return (
                <motion.div
                  key={file.id}
                  initial={{ opacity: 0 }}
                  animate={{ opacity: 1 }}
                  layout
                  onContextMenu={(e) => handleContextMenu(e, file, "file")}
                  className="group flex cursor-pointer select-none items-center gap-3 rounded-xl px-3 py-2.5 transition-colors hover:bg-muted"
                >
                  <Icon className={cn("h-5 w-5 shrink-0", getFileColor(file))} />
                  <span className="min-w-0 flex-1 truncate text-sm text-foreground">{file.name}</span>
                  <span className="text-xs text-muted-foreground">{formatBytes(file.size)}</span>
                  <button
                    onClick={(e) => { e.stopPropagation(); handleContextMenu(e, file, "file"); }}
                    className="grid h-7 w-7 place-items-center rounded-full opacity-0 transition-opacity group-hover:opacity-100 hover:bg-muted"
                  >
                    <MoreHorizontal className="h-3.5 w-3.5 text-muted-foreground" />
                  </button>
                </motion.div>
              );
            })}
          </div>
        )}
      </div>

      {/* Context menu */}
      <AnimatePresence>
        {contextMenu && (
          <ContextMenu
            x={contextMenu.x}
            y={contextMenu.y}
            isFolder={contextMenu.type === "folder"}
            onClose={() => setContextMenu(null)}
            onRename={() => setRenaming({ id: contextMenu.item.id, name: contextMenu.item.name, type: contextMenu.type })}
            onDelete={() => handleDelete(contextMenu.item.id, contextMenu.type)}
            onCopy={() => setPicker({ itemId: contextMenu.item.id, type: contextMenu.type, action: "copy" })}
            onMove={() => setPicker({ itemId: contextMenu.item.id, type: contextMenu.type, action: "move" })}
            onDownload={contextMenu.type === "file" ? () => handleDownload(contextMenu.item as TelegramFile) : undefined}
          />
        )}
      </AnimatePresence>

      {/* Rename modal */}
      <AnimatePresence>
        {renaming && (
          <RenameModal
            name={renaming.name}
            onConfirm={(name) => handleRename(renaming.id, name, renaming.type)}
            onCancel={() => setRenaming(null)}
          />
        )}
      </AnimatePresence>

      {/* Folder picker */}
      <AnimatePresence>
        {picker && (
          <FolderPicker
            folders={folders}
            currentFolderId={currentFolderId}
            title={picker.action === "copy" ? "Copy to…" : "Move to…"}
            onSelect={(targetId) => handleMove(picker.itemId, targetId, picker.type)}
            onCancel={() => setPicker(null)}
          />
        )}
      </AnimatePresence>
    </div>
  );
}
```

---

## 📄 `components/drive-layout.tsx` — NEW

```tsx
"use client";

import { useState } from "react";
import { motion } from "motion/react";
import { LogOut, CloudUpload, FolderOpen, Shield } from "lucide-react";
import { cn } from "@/lib/utils";
import { FileUploadSection } from "./file-upload";
import { FileExplorer } from "./file-explorer";
import { EASE_OUT } from "@/lib/ease";

type Tab = "upload" | "files";

interface DriveLayoutProps {
  onLogout: () => void;
}

export function DriveLayout({ onLogout }: DriveLayoutProps) {
  const [activeTab, setActiveTab] = useState<Tab>("upload");
  const [currentFolderId, setCurrentFolderId] = useState<string | null>(null);
  const [refreshTrigger, setRefreshTrigger] = useState(0);

  const handleUploadComplete = () => {
    setRefreshTrigger((t) => t + 1);
  };

  const handleLogout = async () => {
    await fetch("/api/auth", { method: "DELETE" });
    onLogout();
  };

  const tabs: { id: Tab; label: string; icon: React.ElementType }[] = [
    { id: "upload", label: "Upload", icon: CloudUpload },
    { id: "files", label: "My Drive", icon: FolderOpen },
  ];

  return (
    <div className="flex h-screen flex-col bg-background">
      {/* Header */}
      <header className="flex items-center justify-between border-b border-border px-4 py-3">
        <div className="flex items-center gap-2.5">
          <div className="flex h-8 w-8 items-center justify-center rounded-xl bg-primary text-primary-foreground">
            <Shield className="h-4 w-4" />
          </div>
          <span className="text-sm font-semibold text-foreground">SoFTower Drive</span>
        </div>

        <button
          onClick={handleLogout}
          className="flex items-center gap-1.5 rounded-xl border border-border px-3 py-1.5 text-xs font-medium text-muted-foreground transition-colors hover:bg-muted hover:text-foreground"
        >
          <LogOut className="h-3.5 w-3.5" />
          Sign out
        </button>
      </header>

      {/* Tab switcher */}
      <div className="flex border-b border-border px-4">
        {tabs.map(({ id, label, icon: Icon }) => (
          <button
            key={id}
            onClick={() => setActiveTab(id)}
            className={cn(
              "relative flex items-center gap-2 px-4 py-3 text-sm font-medium transition-colors",
              activeTab === id ? "text-foreground" : "text-muted-foreground hover:text-foreground"
            )}
          >
            <Icon className="h-4 w-4" />
            {label}
            {activeTab === id && (
              <motion.div
                layoutId="tab-underline"
                className="absolute bottom-0 left-0 right-0 h-0.5 bg-foreground"
                transition={{ duration: 0.22, ease: EASE_OUT }}
              />
            )}
          </button>
        ))}
      </div>

      {/* Content */}
      <div className="flex-1 overflow-hidden">
        {activeTab === "upload" ? (
          <div className="h-full overflow-y-auto p-4">
            <div className="mx-auto max-w-2xl space-y-2">
              <div className="mb-4">
                <h2 className="text-base font-semibold text-foreground">Upload Files</h2>
                <p className="text-xs text-muted-foreground">
                  {currentFolderId
                    ? "Uploading to current folder"
                    : "Uploading to My Drive (root)"}
                </p>
              </div>
              <FileUploadSection
                currentFolderId={currentFolderId}
                onUploadComplete={() => {
                  handleUploadComplete();
                  // Switch to files tab after upload
                  setTimeout(() => setActiveTab("files"), 1500);
                }}
              />
            </div>
          </div>
        ) : (
          <FileExplorer
            refreshTrigger={refreshTrigger}
            onFolderChange={setCurrentFolderId}
          />
        )}
      </div>
    </div>
  );
}
```

---

## 📄 `app/page.tsx` — UPDATED (login page)

```tsx
"use client";

import { useEffect, useState } from "react";
import { LoginForm } from "@/components/login-form";
import { DriveLayout } from "@/components/drive-layout";

export default function Home() {
  const [authenticated, setAuthenticated] = useState<boolean | null>(null);

  useEffect(() => {
    // Check if already logged in
    fetch("/api/auth", { method: "HEAD" })
      .then((res) => setAuthenticated(res.ok))
      .catch(() => setAuthenticated(false));
  }, []);

  if (authenticated === null) {
    return (
      <div className="flex h-screen items-center justify-center">
        <div className="h-6 w-6 animate-spin rounded-full border-2 border-border border-t-foreground" />
      </div>
    );
  }

  if (!authenticated) {
    return <LoginForm onSuccess={() => setAuthenticated(true)} />;
  }

  return <DriveLayout onLogout={() => setAuthenticated(false)} />;
}
```

---

## 📄 `app/api/auth/route.ts` — ADD `HEAD` method (add to existing file)

Update the existing `app/api/auth/route.ts` to add a HEAD method for session check:

```typescript
import { NextRequest, NextResponse } from "next/server";
import * as OTPAuth from "otpauth";
import { SignJWT, jwtVerify } from "jose";

const USER_ID = process.env.AUTH_USER_ID!;
const TOTP_SECRET = process.env.TOTP_SECRET!;
const JWT_SECRET = new TextEncoder().encode(process.env.JWT_SECRET!);

// HEAD - check if session is valid
export async function HEAD(req: NextRequest) {
  const token = req.cookies.get("auth_token")?.value;
  if (!token) return new NextResponse(null, { status: 401 });
  try {
    await jwtVerify(token, JWT_SECRET);
    return new NextResponse(null, { status: 200 });
  } catch {
    return new NextResponse(null, { status: 401 });
  }
}

export async function POST(req: NextRequest) {
  const { userId, totpCode } = await req.json();

  if (userId !== USER_ID) {
    return NextResponse.json({ error: "Invalid user ID" }, { status: 401 });
  }

  const totp = new OTPAuth.TOTP({
    secret: OTPAuth.Secret.fromBase32(TOTP_SECRET),
    algorithm: "SHA1",
    digits: 6,
    period: 30,
  });

  const delta = totp.validate({ token: totpCode, window: 1 });
  if (delta === null) {
    return NextResponse.json({ error: "Invalid authentication code" }, { status: 401 });
  }

  const token = await new SignJWT({ userId })
    .setProtectedHeader({ alg: "HS256" })
    .setIssuedAt()
    .setExpirationTime("24h")
    .sign(JWT_SECRET);

  const response = NextResponse.json({ success: true });
  response.cookies.set("auth_token", token, {
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "lax",
    maxAge: 60 * 60 * 24,
    path: "/",
  });

  return response;
}

export async function DELETE() {
  const response = NextResponse.json({ success: true });
  response.cookies.delete("auth_token");
  return response;
}
```

---

## 📄 `next.config.ts` — UPDATED

```typescript
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  experimental: {
    serverActions: {
      bodySizeLimit: "2200mb",
    },
  },
  api: {
    bodyParser: {
      sizeLimit: "2200mb",
    },
  },
};

export default nextConfig;
```

---

## ✅ Setup & Run Instructions

**1. Install dependencies:**
```bash
npm install
```

**2. Create `.env.local`** — fill in your Telegram bot token, 4 channel IDs, set `AUTH_USER_ID=250919`, generate a TOTP secret.

**To generate a TOTP secret**, run this in Node:
```js
const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ234567';
let s = '';
for(let i=0;i<32;i++) s += chars[Math.floor(Math.random()*32)];
console.log(s); // put this in TOTP_SECRET
```

**3. Set up Google Authenticator:**
- Install the app → tap `+` → `Enter setup key`
- Name: `SoFTower Drive`, Key: your `TOTP_SECRET`, Type: **Time-based**
- Your fixed login ID is `250919`

**4. Create Telegram Bot:**
- Message `@BotFather` on Telegram → `/newbot` → get token
- Add the bot as **admin** to each channel
- Get channel IDs (forward a channel message to `@userinfobot`)

**5. Run:**
```bash
npm run dev
```

Open `http://localhost:3000` → login with ID `250919` + Authenticator code → upload & manage files!