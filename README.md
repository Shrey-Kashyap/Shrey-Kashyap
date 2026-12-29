# Shrey Kashyap

I’m a software engineer at Fastenal India in Bengaluru. I started in QA, and I’m still drawn to the mistakes that slip through a perfectly working system.

**Product management & engineering** · NIT Jamshedpur ’25 · MBA candidate

## The misplaced decimal

A jacket sells for **\$129.00**. The supplier’s spreadsheet says **\$12.90**. The SKU matches. The price is a valid number. Should the store accept the change?

I built [SafePrice](https://github.com/Shrey-Kashyap/SafePrice) to give Shopify merchants a chance to catch mistakes like this before importing a file. A 90% discount could be a typo or a clearance sale. That’s why the merchant gets the final call.

**[Try SafePrice](https://safeprice.retailops.workers.dev/)** · [Watch the walkthrough](https://github.com/Shrey-Kashyap/SafePrice/blob/main/docs/demo/demo.mp4) · [Read the code](https://github.com/Shrey-Kashyap/SafePrice/tree/main/src/app)

<details>
<summary><strong>Why do four approved changes produce five rows?</strong></summary>

In the [sample catalogue](https://github.com/Shrey-Kashyap/SafePrice/blob/main/docs/demo/01-northline-shopify-catalogue.csv), the jacket comes in two sizes. The merchant approves the medium at \$135 and leaves the small at \$129. SafePrice includes both sizes in the export so the small keeps its original price.

That fifth row matters. If the preview just said “5 updates,” the merchant would have good reason to wonder which extra price they’d approved.

[Follow the example step by step](https://github.com/Shrey-Kashyap/SafePrice/blob/main/docs/demo/transcript.md)

</details>

## Other things I’ve built

### [OutcomeGuard](https://github.com/Shrey-Kashyap/outcomeguard)

An employee leaves. The offboarding request succeeds. Fifteen minutes later, can they still sign in?

I used ASP.NET Core and SQLite to track the events that answer that question. An incident stays open until there’s evidence that access was revoked.

[Product brief](https://github.com/Shrey-Kashyap/outcomeguard/blob/main/docs/product.md) · [Architecture decisions](https://github.com/Shrey-Kashyap/outcomeguard/blob/main/docs/architecture.md)

### [ReelForge](https://github.com/Shrey-Kashyap/ReelForge)

I wanted to automate the repetitive parts of making a short film and still have a say in the final cut. A Python pipeline turns a script into narrated scenes and renders an MP4 for review before scheduling.

[Watch *Signal*](https://github.com/Shrey-Kashyap/ReelForge/blob/main/apps/web/public/signal.mp4) · [Run the pipeline](https://github.com/Shrey-Kashyap/ReelForge/blob/main/docs/how-to-use.md)

### [Asterwind](https://github.com/Shrey-Kashyap/Asterwind)

A quiet browser game about guiding an ember through the sky. I wanted a missed ring to feel recoverable. It costs one of three sparks, and the ring comes back around.

[Play in your browser](https://shrey-kashyap.github.io/Asterwind/)

---

[Recent merged pull requests](https://github.com/search?q=author%3AShrey-Kashyap+is%3Apr+is%3Amerged+is%3Apublic+sort%3Aupdated-desc&type=pullrequests) · [All repositories](https://github.com/Shrey-Kashyap?tab=repositories)
