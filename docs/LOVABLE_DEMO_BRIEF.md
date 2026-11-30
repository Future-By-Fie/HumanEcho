# Lovable Build Brief — HumanEcho Clickable Demo

Build a polished, responsive, clickable web-app prototype for **HumanEcho — Where human lives continue to speak.**

This is a product-experience demo, not a production backend. The goal is to show how familiar capabilities can be packaged into a warm, meaningful personal archive.

## Product essence

HumanEcho helps people preserve authentic voices, stories, photographs, experiences, personality, family history and practical knowledge for future generations.

**Preserve the person, not merely information about the person.**

Do not build an AI avatar, synthetic person, digital twin or chat interface that pretends to be the archive owner. AI may be represented as an optional assistant for transcription, summaries and organisation, but the original media and the person's own words must remain central.

## Visual direction

- Warm, human, calm and timeless.
- Editorial rather than corporate SaaS.
- Soft warm-white / parchment backgrounds, restrained charcoal text and muted natural accent colours.
- Generous whitespace, thoughtful typography and high-quality image treatment.
- Use authentic-feeling family photographs, portraits, handwritten notes and documentary-style imagery.
- Avoid sci-fi visuals, glowing interfaces, neon, holograms, generic dashboard clutter and excessive animation.
- Accessible contrast, readable type and clear controls.
- Mobile-first responsive layout, with a polished desktop experience too.

The product should feel like a beautiful personal archive or a carefully curated family album — not a technical file manager.

## Main navigation

Use a simple left sidebar on desktop and compact mobile navigation:
- My Archive
- Stories
- Life Timeline
- Collections
- Shared with Me
- Settings

## Screens and interactions

### 1. My Archive — dashboard
Create a warm welcome header such as “A life, told in your own words.”

Show:
- A featured personal story with portrait / cover image.
- Recent stories.
- A simple timeline preview.
- Collections such as Childhood, Family, Places, Work & Craft, Life Lessons.
- A prominent “Add a story” action.
- A subtle progress / archive overview, but do not gamify grief or legacy.

Use realistic fictional sample data. Do not use real private information.

### 2. Add a Story — guided capture flow
The primary action opens a simple step-by-step flow:
- Choose: Write a story, Add audio, Add video, Add photographs.
- Add a title and optional description.
- Add date or approximate period.
- Add people, place and themes (optional).
- Choose visibility: Only me, Selected people, Family group.
- Save as draft or add to archive.

For the prototype, media selection can use a simulated upload interaction and sample preview. Make it clear that upload/storage is simulated. Do not claim to record, transcribe or store real media unless an actual integration exists.

### 3. Stories — library
Show cards or rows with:
- Thumbnail / media type.
- Story title.
- Date or period.
- Short excerpt.
- People / tags.
- Visibility indicator.

Include working search and filters for media type, period and collection. Use local demo state so the interactions visibly work.

### 4. Life Timeline
A visually clear chronological view of stories and life events. Support approximate dates such as “Early 1970s” or “Around 1998” as well as exact dates. Selecting an event opens its story detail.

### 5. Story Detail
Make this the emotional centre of the demo:
- Large title and date.
- Portrait or media preview.
- Original story text or transcript.
- Related photographs.
- People, place and themes.
- Visibility state.
- Edit and share controls.

Clearly label a sample transcript as a transcript, not the original recording. Keep the original media visually distinct from AI-assisted text.

### 6. Collections
Show themed collections with covers and story counts. Opening a collection filters to its stories.

### 7. Sharing and privacy
Create an understandable access panel:
- Only me.
- Selected people.
- Family group.

For the demo, these are illustrative UI states only. Do not implement real invitations or imply secure access control. Explain in small helper text that actual sharing and permissions will be implemented in a later production phase.

### 8. Settings
Show profile basics, archive preferences, export / download concept and privacy information. Export may be a non-functional prototype action with a clear “Coming later” state.

## Sample content

Use a coherent fictional archive for one person, for example “Elsa Andersson”, with 6–8 varied stories:
- “The summer at the lake” — childhood memory with a photograph.
- “How my father taught me to fish” — family / skill story.
- “My first day at work” — work-life memory.
- “The old workshop” — craft and practical knowledge.
- “A letter to my grandchildren” — written message.
- “The journey south” — family / place story.
- “Sunday dinners” — family tradition.

Include a mix of text, audio and video story types, but use clearly marked sample media and simulated playback where necessary. All names and stories are fictional demo content.

## Prototype behaviour

- Navigation works between all screens.
- Add-story flow works and adds a new item to local demo state.
- Search and filters work.
- Timeline events open the correct story.
- Collection cards open filtered collections.
- Visibility controls can be changed and shown on story cards/details.
- Provide useful empty states and confirmation feedback.
- Make the primary flows testable without sign-in.

## Explicitly out of scope for this demo

- Do not add healthcare, clinical follow-up, patient monitoring or medical workflows to this first prototype.
- Do not use real patient information or health data, even for testing.
- Do not imply that HumanEcho is a medical, diagnostic, triage or clinical decision-support product.

Healthcare follow-up conversations are documented as a possible future application in the product brief only. They require separate discovery, specialist review and a dedicated privacy, security and regulatory design.

## Technical boundaries

- Build the front end with reusable components and clean, maintainable structure.
- Use local demo data / local state for prototype interactions.
- Do not add a real database, authentication, payment provider, media storage, AI service or external integrations unless separately requested.
- Do not store sensitive real-life stories in this demo.
- Do not claim encryption, secure storage, permanent preservation, automatic backups or posthumous release.
- Keep the prototype easy to connect to a real backend later.

## Definition of done

A visitor can:
1. Understand HumanEcho's purpose from the first screen.
2. Browse a believable personal archive.
3. Add a fictional story using the guided flow.
4. Find it in Stories and on the timeline.
5. Open and explore a story.
6. Change its illustrative visibility setting.
7. Navigate the experience on desktop and mobile.

The result should feel like a coherent product worth showing to potential users, collaborators and investors — not a generic admin dashboard.
