# KALPYRA ✦ Dream · Connect · Create

## What is KALPYRA?

KALPYRA is a multilingual collaboration platform for India's makers, sellers, buyers, students, farmers, schools and communities. It helps people find each other and work together across language barriers, so a craftsperson in Jaipur who speaks Hindi can sell to a school in Nagpur, get packaging ideas from a studio in Mumbai and chat with a student in Kochi. Each person uses KALPYRA entirely in their own language.

KALPYRA works in **English and all 22 scheduled languages of India**: Assamese, Bengali, Bodo, Dogri, Gujarati, Hindi, Kannada, Kashmiri, Konkani, Maithili, Malayalam, Manipuri (Meetei Mayek), Marathi, Nepali, Odia, Punjabi, Sanskrit, Santali (Ol Chiki), Sindhi, Tamil, Telugu and Urdu. Urdu, Kashmiri and Sindhi use a right-to-left layout.

### What you can do

| Section | What it does |
|---|---|
| **Discover** | Find people by name, skill, category or language |
| **Product Showcase** | List products with photos, price and location; filter and save favourites |
| **Smart Matches** | Pairs what one person needs with what another offers |
| **Buyers** | Post requirements and see matching products from sellers |
| **Product Improvement** | Ask the community for advice on design, packaging, materials and marketing |
| **Idea Sharing** | Share ideas, request collaboration and turn an idea into a project |
| **Community Projects** | Join projects and track their progress |
| **Connections & Messages** | Connect with people and chat across languages |
| **Profile** | Skills, needs, languages known, avatar or photo |

### Chat across languages

Every message keeps its original text and language, and each person reads it in their own language. Under each message you send, you can see exactly what the other person reads. For messages you receive, the original text is one tap away.

## How to run it

The whole project is one file, `index.html`, with all images, translations and code inside it.

- **On your computer:** double-click `index.html`. It works offline, apart from the web fonts.
- **On GitHub Pages:** upload `index.html` and `README.md` to a repository, then turn on Pages (Settings → Pages → deploy from `main`, root folder).

There is no installation, build step or server. This is a prototype: the data is sample data saved in your browser, and messages are not actually delivered. **Settings → Reset demo data** starts over.

## Translation today

- **Built in, works offline:** all menus, buttons, forms and help text, and all the sample content (people, places, products, posts and chat), in all 23 languages.
- **Needs a translation service:** new posts, comments and chat messages that users type. Without a service connected, they are shown as written, with a short note saying so.
- **Quality:** translations are drafts and should be reviewed by native speakers. Bodo, Dogri, Kashmiri, Konkani, Maithili, Manipuri, Sanskrit, Santali and Sindhi especially need careful review before a public release.

## Future plans: integrating Param-Translate

We plan to make **Param-Translate**, BharatGen's translation model, the core of KALPYRA's translation engine.

1. **Live translation of everything people write.** Product listings, buyer requirements, ideas, comments and profiles will be translated by Param-Translate into each reader's language as soon as they are posted.
2. **Real-time chat translation.** Each person writes in their own language and reads replies in theirs. The original stays one tap away, and the sender can see what the receiver reads.
3. **Better-quality interface translations.** We will use Param-Translate to improve the current draft translations for all 22 languages, then have native speakers review them.
4. **Beyond the 22 languages.** We will expand to India's many other languages and dialects, such as Bhojpuri, Tulu, Khasi, Mizo and Kokborok.
5. **Translation memory and feedback.** Approved translations will be stored and reused, so common phrases stay consistent. Native speakers will be able to suggest corrections in the app, and the approved fixes will improve the model.
6. **Voice.** We will add speech input and read-aloud in Indian languages, alongside Param-Translate, for users who prefer speaking to typing.

**Connecting it is a one-line change.** The app already has a slot for a translation service. In `index.html`, find `window.KALPYRA_CONFIG` and set `translateUrl` to the Param-Translate endpoint. The service needs to accept and return:

```
POST { "source": "Telugu", "target": "Hindi", "texts": ["…"] }
→    { "translations": ["…"] }
```

Alongside Param-Translate, we also plan semantic matching with Param embeddings, so needs and offers written in different languages can be matched by meaning. A real backend with sign-in, message delivery and payments is planned as well.

---
*Built with ✦ for Bharat.*
