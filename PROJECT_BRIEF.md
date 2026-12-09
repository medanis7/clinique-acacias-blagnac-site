PROJECT_NAME: clinique-acacias-blagnac
REPO_NAME: clinique-acacias-blagnac-site
CLIENT_NAME: Clinique Vétérinaire des Acacias
CLIENT_TYPE: Clinique Vétérinaire (Chiens, Chats & Nouveaux Animaux de Compagnie)
CLIENT_CITY: Blagnac, France
CLIENT_ADDRESS: 42 Avenue Lucien Servanty, 31700 Blagnac, France
CLIENT_URL: https://clinique-veterinaire-des-acacias.fr/
CLIENT_EMAIL: cvacacias31700@gmail.com
CLIENT_PHONE: +33 5 61 71 24 02 (05 61 71 24 02)
LANGUAGE: French

CURRENT_SITE_WEAKNESSES:
- Despite a strong local reputation in Blagnac, their current WordPress site feels dated and cluttered, displaying raw blog/archive widgets ("mars 2020", "décembre 2019", "Méta / Connexion"), inconsistent capitalization ("Infos pratiqueS"), no online appointment request form, and no structured FAQ to help pet owners get quick answers before calling.
- Upgrading to a clean, modern, mobile-first French veterinary website with a fast appointment request form and clear FAQ will help convert more local pet owners in Blagnac and reduce repetitive phone calls at reception.

BUSINESS_DETAILS:
- Tagline from site: "Ils adoreront y revenir !"
- Opening Hours (Accueil public): Lundi au Vendredi de 8h00 à 12h00 et de 14h00 à 19h00 ; Samedi de 8h30 à 13h00.
- Consultations sur Rendez-Vous: Lundi au Vendredi de 8h30 à 12h00 et de 14h00 à 19h00 ; Samedi de 8h30 à 13h00.
- Practical Perk: Parking privé à disposition devant la clinique (42 Av. Lucien Servanty, Blagnac).
- Emergency / After-Hours Guidance (from their site): En cas de fermeture de la clinique ou d'urgence en dehors des horaires, orientation vers la Clinique Vétérinaire Vet-Urgentys (33 Route de Bayonne, 31300 Toulouse — 05 61 11 21 31).
- Core Veterinary Services (crawl `/nos-services/` and `/lequipe-de-la-clinique/` during `client-research` for exact details): Médecine générale & consultations préventives, Vaccinations & identification (puce électronique), Chirurgie générale & des tissus mous, Imagerie médicale & analyses, Dentisterie vétérinaire, Conseils nutrition & suivi senior.

INTERACTIVE_BOOKING_AND_MEDIA_RULES:
- Crawl `https://clinique-veterinaire-des-acacias.fr/` (including `/lequipe-de-la-clinique/`, `/nos-services/`, `/contact/`, `/mentions-legales/`) during `client-research` to extract the real clinic email, team names, exact services, social media URLs (`facebook_url`, `instagram_url`, `linkedin_url`), and download real clinic logo/photos into `public/images/client/`, marking every asset truthfully as `[REAL]` or `[GENERIC_STOCK]` in `CLIENT_RESEARCH.md`.
- Build the entire website in natural, polished French (`lang="fr"`) in `public/` (`public/index.html` + `public/data/content.json`).
- Include an interactive **"Demande de Rendez-Vous"** form in French (Nom du propriétaire, Téléphone, Email, Nom & espèce de l'animal: Chien / Chat / NAC, Motif de consultation, Créneau souhaité, Message) that validates inputs, generates an instant recap, and offers one-click email/call action.
- Include an interactive **FAQ (Questions Fréquentes)** accordion in French answering common Blagnac pet-owner questions (prise de rendez-vous, parking sur place, calendrier de vaccination, préparation avant une chirurgie/anesthésie, gestion des urgences le soir et le week-end avec Vet-Urgentys).
- Do NOT create `public/admin.html`.

OUTREACH_AND_DEPLOYMENT:
- Deploy `public` strictly to Cloudflare Pages (`https://clinique-acacias-blagnac.pages.dev` — NEVER `*.workers.dev`).
- Create the Gmail outreach draft strictly in natural, warm French following `High-Reply Human Outreach Draft Rules` in `ship-notify-log/SKILL.md`:
  - Greet the team warmly in French, praise their strong reputation in Blagnac, gently note that their current site feels dated and lacks an easy online appointment request form and FAQ for pet owners on mobile, and share `https://clinique-acacias-blagnac.pages.dev` as a modern, reassuring preview built to bring in more local clients effortlessly.
  - Honestly disclose in French whether real photos/logo from their site were used or temporary placeholders.
  - NO em-dashes, NO bullet lists, NO pricing or admin panel mentions, and end with the clean signature:
    Anis
    Fondateur, Anixis
- Sync the client row to Google Sheets CRM (`~/.config/opencode/config/crm.json`) via `add_client` with `status: "Drafted"`.
