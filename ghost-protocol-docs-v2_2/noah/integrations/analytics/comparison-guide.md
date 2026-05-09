Source: https://docs.trynoah.ai/integrations/analytics/comparison-guide.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.trynoah.ai/llms.txt
> Use this file to discover all available pages before exploring further.

# Analytics comparison guide

> Choose between Google Analytics, Mixpanel, and AdSense for tracking traffic, understanding user behavior, and monetizing your Noah apps.

<Info>
  **Track traffic, understand user behavior, or monetize with ads.** Noah supports multiple analytics integrations, each for a different purpose. This guide helps you choose the right one for your app.
</Info>

## Quick answer

* **Website traffic and audience insights** – Use **Google Analytics**.
* **Product analytics and user behavior** – Use **Mixpanel**.
* **Ad monetization and revenue** – Use **AdSense**.

If you only want to understand where visitors come from and which pages they view, Google Analytics is usually enough. If you want to track specific user actions, build funnels, and analyze retention, use Mixpanel. If your main goal is to earn revenue from display ads, use AdSense.

## Comparison

Here is a high-level comparison of Google Analytics, Mixpanel, and AdSense in the context of Noah.

| Feature                 | Google Analytics                                    | Mixpanel                                        | AdSense                         |
| ----------------------- | --------------------------------------------------- | ----------------------------------------------- | ------------------------------- |
| **Best for**            | Website traffic and audience data                   | Product analytics and user behavior             | Display ad monetization         |
| **Tracks**              | Page views, sessions, traffic sources, demographics | Custom events, user actions, funnels, retention | Ad impressions, clicks, revenue |
| **Real-time data**      | Yes                                                 | Yes                                             | Limited (daily reports)         |
| **Funnel analysis**     | Basic                                               | Advanced, multi-step                            | No                              |
| **Retention tracking**  | Limited                                             | Built-in cohort analysis                        | No                              |
| **User identification** | Limited                                             | Built-in identify + profiles                    | No                              |
| **A/B testing**         | No native A/B testing                               | No native (use with Optimizely)                 | No                              |
| **Revenue tracking**    | E-commerce tracking                                 | Custom event properties                         | Automatic (ad revenue)          |
| **Connection method**   | Measurement ID                                      | Project Token                                   | Publisher ID                    |
| **Pricing**             | Free (GA4)                                          | Free up to 20M events/month                     | Revenue share                   |

## When to use Google Analytics

Use **Google Analytics** when you want to:

* See **where visitors come from** (search, social, referrals, campaigns)
* Understand **which pages** users view and how long they stay
* Track **basic conversions** such as sign-ups or checkout completions
* Share **standard web analytics reports** with marketing or growth teams

In Noah, Google Analytics is a good default for most public-facing sites and marketing pages you generate. It gives you a broad picture of who visits your DApp or app and how they move between pages.

Learn how to connect it in the [Google Analytics integration guide](/integrations/analytics/google-analytics).

## When to use Mixpanel

Use **Mixpanel** when you want to:

* Track **specific user actions** like button clicks, purchases, or feature usage
* Build **conversion funnels** to see where users drop off
* Analyze **user retention** with cohort analysis
* **Identify users** and attach properties to their profile
* Set **super properties** that are sent with every event automatically

In Noah, Mixpanel is ideal when you need product-level insights — understanding what users do inside your app, which features they use, and how they convert.

Learn how to connect it in the [Mixpanel integration guide](/integrations/analytics/mixpanel).

## When to use AdSense

Use **AdSense** when your priority is **monetizing content with display ads**, not tracking product behavior:

* Earn revenue from **page views and ad clicks** on your site
* Place **contextual ads** alongside your content
* Monetize blogs, documentation, and other content-heavy sites

In Noah, AdSense is useful if you generate content sites or blogs and want to add ads in sidebars, headers, or between sections.

Learn how to connect it in the [AdSense integration guide](/integrations/analytics/adsense).

## Using tools together

You can combine tools to cover different parts of your funnel:

* **Google Analytics + Mixpanel** – Use GA for traffic/acquisition insights and Mixpanel for deep product behavior tracking.
* **Google Analytics + AdSense** – Use GA to understand which pages drive the most traffic and engagement, and AdSense to monetize those page views with ads.
* **All three** – GA for traffic, Mixpanel for user behavior, AdSense for monetization.

In a typical Noah project:

* Add **Google Analytics** to your main site or DApp to understand traffic.
* Add **Mixpanel** to track user actions, funnels, and retention.
* Add **AdSense** to specific content-heavy routes where ads make sense.

## Browse analytics integrations

<CardGroup cols={3}>
  <Card title="Google Analytics" icon="chart-line" href="/integrations/analytics/google-analytics">
    Website traffic, audience insights, and conversion tracking.
  </Card>

  <Card title="Mixpanel" icon="chart-mixed" href="/integrations/analytics/mixpanel">
    Event tracking, user identification, and behavioral analytics.
  </Card>

  <Card title="AdSense" icon="rectangle-ad" href="/integrations/analytics/adsense">
    Display ad monetization for content sites.
  </Card>
</CardGroup>
