# Vendor-Copilot-Auto-Basket-Optimizer


## Overview

Vendor Copilot is a procurement assistant for small and mid-sized restaurants.
It goes beyond invoice digitization or static reporting by producing daily, ready-to-use purchase order drafts, combining supplier prices, delivery constraints, and your restaurant’s preferences.

Instead of chasing invoices or scanning multiple supplier portals, you get a single recommendation on how to buy today, tailored to your operation.

Why It’s Different

Most restaurant software focuses on:

Digitization – invoice OCR, cost tracking, COGS dashboards

Marketplaces – browsing and manually placing orders

Vendor Copilot does something neither group offers:

Monitors supplier price changes daily

Accounts for MOQs, shipping thresholds, and delivery days

Learns each restaurant’s substitution tolerances and brand preferences

Suggests the optimal supplier mix automatically

Core Features

## 📦 Auto-Basket Optimization

Generates purchase orders across multiple suppliers, minimizing real cost under actual constraints

Three modes: Save (cost focus), Easy (fewer vendors), Quality (brand strict)

## 🧾 Credit Guard

Automatic cross-check of orders, deliveries, and invoices

Flags shortages, overcharges, or substitutions → recover missed credits

## 📊 Forward-Buy for Shelf-Stables

Detects temporary dips (oil, cans, dry goods)

Suggests small forward purchases within storage/cash limits

## 🍽 Menu Nudge

Weekly alert on the top 3 menu items with rising food cost

Helps adjust pricing, portioning, or specials without heavy reporting

## 🧠 Store-Specific Learning

Remembers overrides, preferred vendors, and brand tolerances

Gets better each week as you accept or reject suggestions

## How It Works

Supplier data comes from CSV price lists, invoices (OCR), or email attachments

Daily monitor detects changes, spikes, or deals

Optimizer builds a purchase order draft with savings estimates and reasons

Owner reviews, overrides if needed, and approves with one click

## Expected Impact

0.5–1.5% / week from smarter supplier splits

0.3–0.8% from invoice credit recovery

0.4–1.0% from forward-buys on shelf-stables

0.5–1.5% from menu cost nudges

Total realistic range: 2–4% weekly savings equivalent

For a $10,000/week purchasing volume, that’s $9k–25k per year in net effect — without renegotiating supplier contracts.

## Tech Stack (MVP)

Frontend: React / Expo

Backend: Supabase (Postgres, Auth, Storage)

OCR: Tesseract.js + normalization

Optimization: Greedy + local search (upgradable to OR-Tools MILP)

Hosting: Vercel + Supabase Edge Functions

## Roadmap

MVP: CSV/OCR input, daily monitoring, auto-basket optimizer

Phase 2: Credit Guard, menu nudges, substitution learning

Phase 3: Forward-buy engine, supplier reliability scoring, multi-location support
