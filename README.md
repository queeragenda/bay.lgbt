# overview
This is an events aggregator for San Francisco Bay, hand-built and curated with love!

# Development

You can use the `dev` task to run the development environment locally. This will start up bay.lgbt on [localhost:3000](http://localhost:3000).

```
$ npm install --locked
$ npm run dev
```

## Environment Variables

There are a number of environment variables that you can set locally to influence the dev environment. Our server library Nitro has [its own variables](https://nitro.build/deploy/runtimes/node#environment-variables) as well. If a variable has a default value, it is indicated below.

```env
# Port the dev server should listen on
NITRO_PORT=3000

EVENTBRITE_API_KEY

GOOGLE_CALENDAR_API_KEY

# These next variables are required for displaying Instagram event data
INSTAGRAM_BUSINESS_USER_ID
FACEBOOK_CLIENT_ID
FACEBOOK_CLIENT_SECRET
BASE_URL

GOOGLE_CLOUD_VISION_PRIVATE_KEY
GOOGLE_CLOUD_VISION_CLIENT_EMAIL

OPENAI_API_KEY

WIX_SYZYGY_COOP_API_KEY
WIX_SYZYGY_COOP_ACCOUNT_ID
WIX_SYZYGY_COOP_SITE_ID
```

# Funding
Donations to keep bay.lgbt running are appreciated! Transparently, here are the costs to maintain the site:
- Domain: $8/mo

# AI Policy
We don't support AI-generated code, commits, or pull requests. The site was developed without the use of AI, and was inspired by the design of https://anarchism.nyc. AI is *currently* used for handling just these two problems: an OCR to read text from Instagram images, and conversion of Instagram descriptions + OCR text into an event JSON. This was done because these problems didn't (don't?) have solutions sufficiently elegant and thorough enough for the time constraints I was in when I made this site. For this reason, and general inaccuracies from this process, and many many more reasons not listed here, please don't host your events on Instagram!
