# Batein

A Next.js chat interface starter with Clerk authentication and theme switching.

## Preview

![Signed-out Batein page](screenshots/preview.jpg)

This local component preview uses simulated signed-out controls. It does not exercise a Clerk login or chat session.

## Local development

Install dependencies with `bun install`, configure a development Clerk application outside version control, and run `bun run dev`. Open [localhost:3000](http://localhost:3000/).

The homepage is in `app/page.tsx`. The root layout provides authentication and theme contexts.
