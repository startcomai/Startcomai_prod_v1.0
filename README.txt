StartcomAI website  -  production package (two verticals: Products and Digital Marketing)

FILES
  index.html                Products: Voice, SMS, RCS, WhatsApp, AI Voice Bot
  digital-marketing.html    Digital Marketing: SEO, Website building, Ads and social, OBD/IVR
  privacy.html              Privacy Policy (your document, with the amendments listed below)
  terms.html                Terms & Conditions (your document, with the amendments listed below)
  404.html                  "Page not found" page (hosts such as GitHub Pages, Netlify and Cloudflare Pages use it automatically)
  robots.txt, sitemap.xml   search-engine files (domain: https://startcomai.com)
  favicon.ico, apple-touch-icon.png   browser tab and phone home-screen icons
  favicon.svg               optional master copy of the logo mark (the pages do not need it)
  README.txt                this file (for you, do not upload)

DEPLOY
  1. Upload every file except README.txt to the ROOT of startcomai.com, all in one folder (links are relative).
  2. Serve over HTTPS. Add the site in Google Search Console and submit https://startcomai.com/sitemap.xml.
  3. Make sure info@startcomai.com and sales@startcomai.com exist and receive mail.
  4. LEADS: with no endpoint set, each form opens the visitor's email app addressed to the right mailbox, and the
     confirmation shows a "Copy details" button for visitors without an email app. To receive leads without
     depending on the visitor's email app, set LEAD_ENDPOINT (a URL that accepts a JSON POST, for example a form
     service or your API) in the CONFIG block near the top of the script, in BOTH html pages. The POST includes
     "route" (sales or info) and "to" so your backend can route it. CONSOLE_URL (same block) switches the Login
     button from "Request console access" to your real console.

EMAIL ROUTING   (CONFIG.EMAILS in both pages; change addresses there)
  info@startcomai.com   general queries, support, console access requests, privacy requests and grievances, notices
  sales@startcomai.com  sales, pricing, quotations, custom queries, billing and billing disputes
  Where they appear:
    - Forms: Get started (header, hero, bottom banner), Resources "Talk to an expert", plan builder "Get a quote" and
      "Get a growth audit" go to sales@. Login "Request console access" and footer "Contact us" go to info@.
      Every form dialog also tells the visitor both addresses.
    - Footer of every page: both addresses, labelled.
    - Consent line in the forms: withdrawal of consent by writing to info@.
    - FAQ "How do I get pricing?" on both pages: sales@ (and info@ for anything else).
    - Privacy Policy section 15 (new): info@ for requests and grievances, sales@ for pricing and billing.
    - Terms & Conditions: 8.3 (billing disputes, sales@), 21 (notices, info@ and sales@), contact note, 8.8.
    - 404 page, legal-page footers and the structured data (JSON-LD) in index.html.

PRICING POLICY
  No prices, plans, rates or "free" offers appear anywhere. Pricing is discussed one on one (Terms 8.1 and 8.8,
  FAQ, footer note). Quotations are confidential and specific to the customer.

CHANGES MADE TO YOUR LEGAL DOCUMENTS (everything else is exactly as you wrote it; Last Updated is now 11th December 2026)
  Privacy Policy
    2    "cookie and similar identifiers" now reads "(where we use them)".
    6    Rewritten to match the site: no advertising or analytics cookies today, technical logs, Google Fonts may
         receive IP address, and a promise to update the policy and ask for consent if that changes.
    15   NEW "Grievances and Contact": info@startcomai.com, response within the time the law allows, and the
         route to the Data Protection Board of India (required content for a notice under the DPDP Rules 2025).
  Terms & Conditions
    1.1  Services now include AI voice products and digital marketing and website services.
    2.5  NEW dashboards, demos and examples are illustrations using sample data and fictional businesses.
    4.1  Lists digital marketing services. 4.5 NEW no guaranteed rankings, leads or returns; ad spend paid to
         platforms; ownership of deliverables per written agreement. 4.6 NEW voice bots are tools the customer
         configures and operates; we do not review use cases or scripts for legal compliance.
    6.6  NEW legal and regulatory information is general only; compliance tools are aids; the customer remains
         responsible (declaring automated calls to the operator, number series, calling hours, disclosure).
    8.1  Pricing is agreed individually and not published ("pricing page" removed). 8.2 Rewritten clearly: price
         changes on notice, discussed first where reasonably practicable. 8.3 Disputes by email to sales@.
         8.8  NEW quotations are specific to the customer, time-limited and not to be shared.
    13.2 Customers must disclose automated or AI-generated voice where the law, a network provider or an operator
         requires it. 21 Notices to us go to info@ (billing to sales@).
  Two typo fixes from the first import still apply: Privacy 1.2 "customers' own customers", Terms 10.2 "30 days'".

COMPLIANCE WORDING ON THE WEBSITE  (checked December 2026; sources differ in places, so keep confirming)
  - Claims such as "enforced by the system", "we handle it", "compliant", "24/7 support" and "you own the code" were
    removed or softened so the site never promises more than the Terms do. The site now says the customer remains
    responsible and that its tools help; footers say the information is general and not an offer or legal advice.
  - AI Voice Bot / compliance checker now reflect: TRAI rules on 140 and 1600 series and DND; automated and AI-voice
    calls declared to the operator (TRAI TCCCPR third amendment, September 2026: confirm its commencement with your
    operator); RBI limits on recovery calls (8 AM to 7 PM, recording with the borrower informed from January 2027);
    IT Rules amendment on AI-generated content (in force 20 February 2026); DPDP Act and Rules 2025 (core duties
    apply from 14 May 2027). This is general information, not legal advice.

PRODUCTION EXTRAS ADDED
  canonical and Open Graph URLs on every page, JSON-LD contact data, robots.txt, sitemap.xml, 404.html, a "Copy
  details" fallback on the forms, and "demo" wording instead of "preview" in the dashboards.

BEFORE LAUNCH, FOR YOU AND YOUR LAWYER
  - Have a lawyer review both legal documents, including the amendments above.
  - Confirm the mailboxes work, and set LEAD_ENDPOINT if you want leads delivered without email apps.
  - Confirm product claims you can deliver: languages, real-time behaviour, interruption handling, handoff, CRM
    and dashboard features, mid-call WhatsApp/SMS, recording and summaries.
  - The API addresses in the developer samples (api.startcomai.com, console.startcomai.com) are illustrative.
  - Dashboards, charts, feeds, simulators and planners use SAMPLE data and are labelled so.
