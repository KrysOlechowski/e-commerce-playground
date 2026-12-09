<div align="center">

# 🌿 E-commerce Playground

**Frontend experiments with the full commerce journey in view.**

A growing sandbox for storefront development, customer journeys, and commerce integrations — built around a fictional plant shop, **Liść i Doniczka**.

![Shopify](https://img.shields.io/badge/Shopify-Storefront-7AB55C?style=flat-square&logo=shopify&logoColor=white)
![Liquid](https://img.shields.io/badge/Liquid-Theme%20development-0D9488?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-Theme%20assets-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Status](https://img.shields.io/badge/Status-Active%20experiments-6366F1?style=flat-square)

[Explore the code](#-inside-the-repository) · [Current experiments](#-current-experiments) · [Roadmap](#-on-the-roadmap) · [Run locally](#-run-locally)

</div>

---

## 🧭 The idea

A storefront is where interface decisions meet product data, inventory, checkout, and customer communication. This repository explores those connections through small, practical experiments.

The starting point is a Shopify development store with a shared fictional catalog: **5 products, 7 variants, and prices in PLN**. The project will expand into analytics, automation, and a second commerce platform, keeping the same business context across experiments.

## 🛠️ Current experiments

### 🌱 Storefront & product data

- **Custom Liquid extension:** a product-care section powered by the `custom.care_instructions` metafield, with a theme-editor visibility toggle, empty-state handling, escaped text, and preserved line breaks.
- **Catalog imports:** JSON source data and Shopify CSV fixtures covering SKUs, variant prices, and stock availability.
- **Merchandising:** rule-based collections, navigation, and collection SEO metadata configured in the development store.

### 🛒 Checkout & customer journeys

- **Purchase scenarios:** variant selection, cart quantities, product-specific discounts, test payments, and inventory restoration after cancellation.
- **Shopify → Klaviyo integration:** product and test-order synchronization checked in the connected accounts.
- **Checkout recovery:** a recovered checkout completed through the test gateway, followed by a purchase event in Klaviyo.
- **Lifecycle flow drafts:** Welcome and Abandoned Checkout scenarios, with consent and purchase conditions under review. Messages remain in Draft; automated delivery has not been validated.

> **Scope:** this repository contains theme code and catalog fixtures. Store configuration, order checks, and Klaviyo experiments take place in connected development accounts; they are not deployable workflow exports.

## 🔎 Inside the repository

| Area | What to explore |
| --- | --- |
| [Product-care section](shopify-theme/sections/product-care.liquid) | Theme-editor settings and section schema |
| [Product-care snippet](shopify-theme/snippets/product-care.liquid) | Metafield rendering and content handling |
| [Product catalog](sample-data/products.json) | Shared fictional products, variants, prices, and stock fixtures |
| [Shopify imports](sample-data/imports/) | CSV fixtures for catalog import experiments |
| [Storefront theme](shopify-theme/) | Liquid templates, sections, snippets, and frontend assets |

The storefront uses **Shopify Horizon 4.5.0** as its base. The custom product-care extension and catalog fixtures are the clearest starting points for reviewing the project-specific work.

## 🚀 On the roadmap

Planned experiments, to be added incrementally:

- **✉️ Email & lifecycle automation** — responsive HTML emails, personalization fallbacks, UTM tagging, and a draft Win-back flow.
- **🛍️ WooCommerce** — a local storefront using the same catalog to compare platform behavior and customization.
- **📊 GA4 & GTM** — commerce events, consent-aware measurement, funnel analysis, and event validation.
- **🔍 SEO & CRO** — technical audits, structured data, performance checks, and testable conversion hypotheses.
- **🧪 QA & APIs** — regression scenarios, accessibility checks, and REST API experiments with Postman.
- **🗃️ SQL & reporting** — synthetic order and event datasets, KPI queries, and dashboards.
- **🔗 n8n integrations** — local webhook workflows with validation, retries, and duplicate handling.

## 💻 Run locally

Requires **Node.js 22.12+**, npm, and access to a Shopify development store. The Shopify CLI is pinned in the project's development dependencies.

```bash
npm ci
npm run shopify -- theme dev --store your-store.myshopify.com --path shopify-theme --theme-editor-sync
```

Replace `your-store.myshopify.com` with your development-store domain and complete the CLI sign-in when prompted. Open the preview URL printed by the CLI.

The preview uses your store's products and configuration. Import [the catalog CSV](sample-data/imports/products-shopify.csv) if you want to use the sample products. The product-care section expects a product metafield named `custom.care_instructions` with the **multi-line text** type.

## 🧩 Experiment boundaries

The project uses fictional catalog data and test payments. Marketing flows stay in Draft. Credentials, customer data, and tokenized recovery links are excluded from the repository.
