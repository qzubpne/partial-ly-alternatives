# Looking for a partial.ly alternative? Compare the real costs, the best replacements, and the cases where Partial.ly is still the right choice

If you want a partial.ly alternative mainly because you think its fee is hidden or unusually high, check the current pricing before you switch. Partial.ly’s live pricing page now lists **Standard at 2% per successful transaction for domestic cards**, with **no setup fee and no monthly fee**, plus standard Stripe processing fees. Some comparison pages still say its fee is unpublished, while some old user reviews mention 5%. Neither reflects the standard price currently shown by Partial.ly.

Partial.ly is still a strong fit when you want to offer your own payment plans—deposits, layaway, pre-orders, scheduled installments, or in-house financing—without lending money to the customer or paying a BNPL provider to fund the purchase. It is a weaker fit when you need deposits tied precisely to a booking date, want a done-with-you launch, or only collect one or two payment plans a year.

A quick disclosure: links to Partial.ly in this article are affiliate links. If you sign up through them, I may earn a commission. I am not recommending it for everyone: the alternatives below are named plainly, including the ones that are cheaper or better for specific jobs.

| Plan | Current price and billing period | Key differences | Get started |
| --- | --- | --- | --- |
| **Standard** | **2% per successful transaction for domestic cards.** No setup fee and no monthly fee. Standard Stripe processing fees are separate. Charged per collected installment, not as one annual or monthly subscription. | Self-serve; connect and start collecting. Includes the platform’s core payment tools. Volume pricing is not included. | [ Open Partial.ly Standard and connect your account](https://partial.ly/?a=yY77u1) |
| **Custom** | Custom pricing. The official page specifies volume discounts but does not publish a rate or monthly minimum. | Adds volume discounts, custom automations, dedicated support, tailored payment flows, and solutions tailored to your business model. | [ Start with Partial.ly and request Custom pricing](https://partial.ly/?a=yY77u1) |

Those are the two plans shown on Partial.ly’s official pricing page. If you process enough volume for 2% to feel material, ask for a Custom quote before building your business case around Standard. Do not assume a discount rate until you have it in writing.

## What Partial.ly actually costs once Stripe and installments are included

The 2% figure is a commission on money collected, not a flat checkout fee on the full order upfront. Partial.ly’s support documentation gives a simple example: on a $100 installment, a 2% commission retains $2 and sends $98 to your Stripe balance before Stripe’s own processing fee.

Standard US card processing is described by Partial.ly as typically **2.9% + $0.30 per successful card charge**. Your actual Stripe rate can differ by payment method, country, card type, or account terms, so use that figure as an illustration rather than a universal quote. ACH or bank-transfer payments generally have lower processing fees than cards.

Here is what that looks like on a **$1,000 order**, assuming domestic US cards at 2.9% + $0.30 and no refunds or disputes:

| Payment structure | Partial.ly commission at 2% | Illustrative Stripe card fees | Combined platform + processing cost | Effective cost on $1,000 collected |
| --- | ---: | ---: | ---: | ---: |
| One $1,000 payment | $20.00 | $29.30 | $49.30 | 4.93% |
| Four $250 installments | $20.00 | $30.20 | $50.20 | 5.02% |
| Ten $100 installments | $20.00 | $32.00 | $52.00 | 5.20% |

The 2% commission stays $20 because the same $1,000 is collected. The card fixed fee is charged again on each installment, which is why ten small payments cost more to process than one large payment. Splitting the same sale into more installments therefore raises processing costs even though Partial.ly’s commission percentage does not change.

Four other cost and cash-flow details matter:

- **Failed payments do not incur Partial.ly’s commission.** It charges on successfully collected amounts and deducts its commission from each payment as it is collected.
- **Approved refunds do not refund Partial.ly’s commission.** If you refund an installment, the commission on that refunded amount is not returned to you. Stripe’s processing fee on the original charge is typically not refunded by Stripe either.
- **Chargebacks tie up money.** The disputed amount is temporarily withheld while the dispute is resolved.
- **You can pass part of the cost to the customer, but the fee is still commissionable.** When creating an offer, Partial.ly lets you set an Interest/Fee as a percentage or fixed amount. That amount is added to the customer’s total and collected through the plan; you receive it minus Partial.ly’s commission. Check local rules and your own terms before labeling or charging such a fee.

Payouts are handled through Stripe. Funds are held briefly by Stripe and paid to your connected bank account on a rolling schedule, typically **2 business days in the US** and **7 days in some international markets**, according to Partial.ly’s support documentation. Most newer merchants use Standard Connect and see payout schedules and history in their Stripe Dashboard. The Payouts section inside Partial.ly applies to legacy Express Connect merchants, so do not be surprised if you cannot find payout details in both places.

👉 [Try Partial.ly’s pay-as-you-go plan on your own Stripe account](https://partial.ly/?a=yY77u1) makes most sense once you have calculated both the 2% commission and per-installment Stripe fees at your real average order value.

## The best Partial.ly alternatives depend on what you are actually replacing

Review-site lists for this search are noisy. Clio is legal practice software, NetSuite is an ERP, QuickBooks Online is accounting software, and Square Point of Sale centers on POS. They may have more reviews or higher general ratings than Partial.ly, but that does not make them close replacements for customizable installment plans, layaway, and deposits. PayPal Payments appears high on several lists for the same reason: it is a major payment tool, not a like-for-like workflow match on its own.

A more useful comparison separates tools by the job they do:

| Option | Published cost structure | Where it beats Partial.ly | Where Partial.ly is stronger | Best fit |
| --- | --- | --- | --- | --- |
| **Partial.ly** | 2% per successful domestic-card transaction on Standard, plus Stripe fees; Custom rates for volume | — | Broad plan control: deposits, layaway, pre-orders, in-house financing, invoicing, and store-oriented workflows without acting as a lender | Merchants that want flexible offers across carts, invoices, and higher-ticket sales |
| **Paythen** | Published **2% per successful transaction**, plus standard Stripe fees; 7-day trial and no fixed fees reported | Similar published headline rate, with WooCommerce and Shopify plugins, Zapier support, self-serve customer pages, and layaway, date-based, pay-your-way, and subscription plan shapes | Partial.ly’s broader established offer and checkout toolkit; Custom option for volume and tailored flows | E-commerce stores that want to compare two similar percentage-priced tools feature by feature |
| **Planpacer** | Published **1% per successful transaction** plus Stripe fees, with **concierge launch from EUR 199** and no monthly subscription | Half the percentage commission of Partial.ly Standard; concierge setup; schedules built around deposits and a dated final balance | No store plugins, layaway, or pre-order modes; much narrower purpose | Retreats, workshops, venues, stays, courses, and bookings with a known completion date |
| **Plain Stripe** | Stripe fees only, with no extra plan-tool commission | Cheapest software route; complete control if you build it yourself | You build and maintain the workflow. Manual invoices also mean manually chasing people | Occasional plans via invoices, or teams with engineers who can own scheduling, retries, notifications, and maintenance |
| **Splitit or Sezzle** | Different commercial models; confirm current merchant terms directly | Frequently compared by shoppers looking for installment or BNPL checkout options. Splitit is praised on G2 for interest-free installments and low merchant fees; Sezzle is positioned around reaching buyers and splitting purchases | Partial.ly is merchant-controlled installment collection, not a direct substitute for every BNPL checkout proposition | Merchants whose main goal is checkout financing or buyer reach rather than simply collecting their own payment schedule |
| **GoCardless** | Check current payment and plan pricing | G2 reviewers associate it with hands-off recurring payments and easy daily use | It is not primarily a flexible cart-level offer builder for deposits, layaway, and pre-orders | Businesses collecting recurring bank-based payments rather than card-first installment offers |
| **Chargebee, Square, PayPal Payments, or QuickBooks Online** | Vary by product and plan | Stronger fit when subscriptions, POS, general payments, or accounting is the core problem | More general-purpose; matching a few payment features is not the same as matching Partial.ly’s offer and plan workflows | Teams replacing a broader billing, payment, or back-office stack |

### Paythen is the closest like-for-like alternative

If your search for a partial.ly alternative is about plan types and e-commerce checkout rather than price alone, Paythen is the first comparison to make. Its published 2% per successful transaction matches Partial.ly Standard’s headline rate before Stripe fees. Its attraction is the combination of plan variety, layaway modes, store plugins, Zapier support, and self-serve customer pages.

That means switching from Partial.ly Standard to Paythen is not an automatic fee cut. The decision should come down to which checkout and customer-management workflow you prefer, how cleanly it fits your store theme, and how its customer-facing plan pages look. Run a real test order, including a failed payment and a customer-facing plan-management step, before moving live volume.

Choose Partial.ly instead if you value its wider checkout and offer feature set, want to use its Custom tier as volume grows, or already have working Shopify, WooCommerce, or BigCommerce integrations that would cost more to rebuild than the fee difference justifies.

### Planpacer is cheaper on percentage, but it solves a narrower problem

Planpacer’s 1% published transaction fee looks compelling next to 2%. Its setup is also different: concierge launch starts from EUR 199 rather than a self-serve-only flow.

The limitation is not a footnote. Planpacer is built around a deposit followed by installments and a final balance tied to a booking date. It does not offer store plugins, layaway, or pre-order modes. It is excellent to evaluate for a retreat deposit with the final balance due 60 days before the retreat date. It is the wrong tool for adding a general layaway or pre-order engine to an online store.

For high-value, dated bookings, do the arithmetic. On $50,000 of successful transactions, a 1% fee is $500 and a 2% fee is $1,000, a $500 difference before Stripe fees. Weigh that against Planpacer’s launch cost, the currency in which you are charged, and whether losing store plugins or pre-order functionality would cost you more than $500 in revenue or labor.

### Plain Stripe is genuinely cheap, but only DIY is genuinely comparable

For a freelancer or small business running one occasional payment plan, send Stripe invoices and follow up manually. Paying a platform commission to automate two or three plans a quarter may not be worth it.

For a real business workflow, “free with Stripe” usually means custom development. The technical pattern is to save a card during the deposit with a SetupIntent, then schedule later PaymentIntents against that saved payment method. After that, someone still owns retries, failed-payment notifications, card updates, plan changes, customer self-service, reporting, and maintenance. Engineering time can exceed a year or two of platform fees.

Partial.ly earns its 2% when its automation and checkout options save more operational work—or convert more stalled sales—than that fee costs. It does not earn it merely by processing a card you could have charged once.

👉 [Check whether Partial.ly Standard’s self-serve setup fits your workflow](https://partial.ly/?a=yY77u1) before paying for development or migrating a working store integration.

## When Partial.ly is the better choice than switching

Partial.ly lets merchants set the down payment, schedule, and terms rather than handing the customer relationship to a lender. Payment frequency can be set weekly, biweekly, or monthly, with customizable offers and plan duration. Its feature set includes Flexible Checkout, Modern Layaway, Smart Deposits, In-House Financing, and Invoicing & Collections. Pre-order, contract and e-signature, and in-house financing workflows are also cited in comparison material.

It connects with tools including Shopify, WooCommerce, BigCommerce, QuickBooks, FreshBooks, Zapier, and n8n. A REST API, webhooks, and an MCP server are listed for custom workflows, and crypto payments are described as supported. Through Stripe, Partial.ly lists 135+ currencies; its current pricing page also advertises 195 countries, 135+ currencies, and 100+ payment methods at platform level. Check the specific payment method, country, currency, and plan flow you intend to use rather than assuming every combination works inside every checkout configuration.

Stay with Partial.ly, or choose it over an alternative, when several of these are true:

- You sell through Shopify, WooCommerce, or BigCommerce and do not want to rebuild cart-to-plan linking.
- You use pre-orders, layaway, contracts, invoicing, or varied customer-built offers—not just a fixed three-installment schedule.
- You want customers paying from their own cards on a schedule, with no credit check and no third-party lender paying you upfront. Partial.ly and the Stripe-based alternatives discussed here do not run customer credit checks for these merchant-controlled plans.
- Your average order value is high enough that even a modest increase in completed sales can outweigh the commission. Partial.ly’s own pricing page quotes a merchant saying that about 33% of purchases around a high-cost item release were made on a Partial.ly plan. Treat that as one merchant’s experience, not a promised conversion lift.
- You need a Custom commercial conversation covering volume discounts, custom automations, dedicated support, or tailored payment flows.

👉 [Open Partial.ly and review the current Standard and Custom options](https://partial.ly/?a=yY77u1) if those capabilities describe your business better than a stripped-down deposit scheduler does.

## Where Partial.ly can disappoint you

The biggest limitation is structural: **you are not paid the full order amount upfront**. Partial.ly automates collection; it does not absorb customer default risk. If many customers stop paying, your reported sales and your cash in the bank diverge. A payment-plan business with weak follow-up can create an expensive accounts-receivable problem for itself.

Customer service and payment disputes also deserve attention. For customer refunds, Partial.ly’s own support guidance tells buyers to contact the merchant: only the merchant is authorized to cancel plans and process refunds. Refunds are processed installment by installment, can only be returned to the card that made the payment, and take approximately **5–10 business days** to clear after processing. A customer changing cards or expecting one single refund transaction can easily become confused.

Store integration and checkout presentation should be tested rather than assumed. Older verified reviews on SoftwareAdvice praised support and ease of taking partial payments, but also complained about editing store code to find the right options and about a cart display that emphasized the plan’s total more prominently than the initial down payment. Those reviews date from 2018, so they are not reliable descriptions of the current interface. They are useful as a test checklist: make sure your checkout clearly shows what the customer pays today, what remains, and when the next payment comes.

There is also a reputation gap worth seeing before you commit. Partial.ly holds **4.4 out of 5 across 90 Capterra reviews** in the Capterra data retrieved for this article. SoftwareAdvice shows **4.4 overall**, with a rating breakdown of 53% five-star, 36% four-star, and 8% three-star. On Trustpilot, however, the profile showed **2.0 out of 5 from 13 reviews**, with a run of strongly negative customer complaints and allegations. A 13-review sample is small, the complaints are user allegations rather than established findings, and buyer-side complaints can reflect disputes with merchants using Partial.ly. Even so, the contrast is real. Read recent reviews, keep your own customer terms clear, and do not rely on one aggregate rating.

## A practical way to choose without wasting a migration

1. **Write down your actual plan shape.** Is it a cart checkout offer, a store layaway, a pre-order, a dated booking balance, an invoice, or a recurring subscription? If two of those matter equally, test both workflows rather than comparing feature counts.
2. **Calculate your effective cost at your installment count.** Add the platform commission to the number of Stripe charges you expect. Recheck the result with one refund per 100 orders and your real failed-payment rate.
3. **Decide whether you need funding or collection.** If you require full upfront payment without merchant default risk, neither Partial.ly nor a simple Stripe payment schedule is a complete answer. Evaluate a properly structured financing or BNPL option and its merchant terms separately.
4. **Run a live-like test.** Place a test order on your own site, complete the first payment, trigger or simulate a failed installment, inspect customer emails, and find out where payouts and refunds appear.
5. **Let existing plans finish where they started.** Moving an active customer’s schedule between platforms creates unnecessary payment and reconciliation risk. Customer history and payouts already sitting in your Stripe account do not disappear because you start new plans with another Stripe-connected tool.
6. **Revisit Custom only with real volume numbers.** Bring monthly processed volume, average order value, domestic-versus-international mix, and expected refund rate to the conversation. That gives Partial.ly something concrete to price against.

## Bottom line

Choose **Paythen** if you want a close e-commerce-oriented comparison at the same published 2% headline commission and prefer its plan types and plugins. Choose **Planpacer** if you collect deposits for dated bookings and its 1% fee plus launch cost beat the value of store plugins and broader offer types. Choose **plain Stripe** for occasional invoices or if you genuinely have the engineering capacity to maintain a custom system. Look at **Splitit, Sezzle, or GoCardless** only when your underlying need is closer to their payment or financing model than to Partial.ly’s merchant-controlled offers.

Choose or stay with **Partial.ly** when you need the broader mix of layaway, deposits, pre-orders, flexible offers, invoicing, store integrations, and custom checkout workflows—and the 2% Standard commission plus Stripe fees still leaves you ahead. At that point, the cheapest alternative is not necessarily the one with the lowest percentage; it is the one that collects the money without creating more work or losing more sales.

👉 [Start with Partial.ly and connect your Stripe account](https://partial.ly/?a=yY77u1) if you have confirmed the workflow fit and the numbers work at your order value. If volume is your main concern, use the same starting point to request Custom pricing before committing large transaction volume to Standard.
