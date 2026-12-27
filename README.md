# FUTURE_PE_03

# FUTURE_PE_03: AI SEO Blog & Content Cluster Generator for Business Websites

## Project Overview
This project is Task 3 of the **Future Interns – Prompt Engineering Internship (2026)**. It features a reusable, agency-grade prompt system designed to plan SEO content clusters and write search-intent-optimized, local-SEO blog posts that help local businesses rank on Google and generate patient/client enquiries.

## Business Chosen
* **Client Persona:** ClearSmile Dental Clinic (Koramangala, Bengaluru)
* **SEO Goal:** Rank for high-intent local dental keywords in Bengaluru and convert organic search traffic into clinic consultations.

## Tools Used
* **Prompt Engineering & Content Generation:** ChatGPT / Claude / Google Gemini
* **Free SEO & Keyword Research:** Google Search (Auto-suggest & People Also Ask), Google Trends, AnswerThePublic
* **Documentation & Delivery:** Google Docs, GitHub

## Prompt Logic & Architecture
The workflow is split into two modular, reusable prompts:
1. **Cluster & Intent Planner (`prompts/01_keyword_cluster_prompt.md`):** Maps seed keywords into a structured Hub-and-Spoke content cluster (1 Pillar + 4 Supporting Blogs), classifies search intent (Informational, Commercial, Transactional), and defines internal linking anchors.
2. **SEO Blog Writer (`prompts/02_seo_blog_writer_prompt.md`):** Enforces strict H1–H3 hierarchy, natural local SEO placement (city + neighborhood + service), anti-fluff readability rules, FAQ schema-ready sections, and conversion-focused clinic CTAs.

## Repository Structure
* `prompts/01_keyword_cluster_prompt.md` — Reusable prompt for keyword intent mapping & cluster architecture
* `prompts/02_seo_blog_writer_prompt.md` — Reusable prompt for long-form SEO blog generation
* `outputs/01_keyword_and_cluster_strategy.md` — Keyword research, search intent breakdown & internal linking plan
* `outputs/02_pillar_blog.md` — Complete long-form Pillar Blog (1,000+ words)
* `outputs/03_supporting_blogs_cluster.md` — 4 complete Supporting Cluster Blogs with internal links

## How to Use
1. Gather 5–10 seed searches using Google Auto-suggest, People Also Ask, or AnswerThePublic.
2. Run `prompts/01_keyword_cluster_prompt.md` with your business details to build the cluster blueprint.
3. Feed each topic from the blueprint into `prompts/02_seo_blog_writer_prompt.md` to generate publish-ready SEO blogs.
