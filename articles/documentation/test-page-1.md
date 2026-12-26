---
title: Test Page 1
description: This is a sample page
---

# This is a test page

{% tabs %}
{% tab title="npm" %}
```bash
npm install penmarkdev
```
{% /tab %}

{% tab title="pnpm" %}
```bash
pnpm add penmarkdev
```
{% /tab %}

{% tab title="yarn" %}
```bash
yarn add penmarkdev
```
{% /tab %}
{% /tabs %}

```ts {% title="app.ts" lines=true %}
export const site = createSite();
```