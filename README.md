# CGS Human Capital Navigator  Prototype v1.0

A single-file, deployable interactive prototype for the CGS Human Capital Navigator  a professional diagnostic and strategic planning tool for human capital leaders.

## Quick Start

Open `navigator-prototype.html` in any modern browser. No build steps. No server required.

## Deployment

### GitHub Pages
1. Go to **Settings > Pages > Deploy from branch** (main, root)
2. 2. Access at: `https://michaelsturdivant-dev.github.io/cgs-navigator-prototype/navigator-prototype.html`
  
   3. ### Netlify (Drag & Drop)
   4. 1. Go to app.netlify.com > Add new site > Deploy manually
      2. 2. Drag `navigator-prototype.html` onto the upload zone
         3. 3. Site is live immediately
           
            4. ## Seeded Profiles
           
            5. | # | Name | Context | Pressure Pattern | Archetype |
            6. |---|------|---------|------------------|-----------|
            7. | 1 | Col. Sarah Hayes | Federal DoD, readiness focus | Surge x Intensity=High | Mission Commander |
            8. | 2 | Rev. Daniel Ortiz | Ministry pastor, volunteer burnout | Crisis x Duration=High | Resilience Anchor |
            9. | 3 | Aisha Khan | Startup founder, alignment focus | Transformation x Spread=High | Surge Catalyst |
           
            10. ## Architecture
           
            11. - Single HTML file, all CSS/JS embedded inline
                - - `sessionState` object holds all runtime state
                  - - `DOCTRINE_RULES` array: 25 rules (DR-1 to DR-25)
                    - - `GOVERNANCE_RULES` array: 8 guardrails (G-1 to G-8)
                      - - `SEEDED_PROFILES` object: 3 pre-built profiles
                        - - `ARCHETYPES` array: 6 archetype definitions
                         
                          - ## Edit Instructions
                         
                          - - Add archetype: push to `ARCHETYPES[]` in JS
                            - - Add doctrine rule: push to `DOCTRINE_RULES[]`
                              - - Add profile: add key to `SEEDED_PROFILES` object
                                - - Modify guardrail: edit `GOVERNANCE_RULES[]` and `evaluateGuardrails()`
                                  - - Change branding: update CSS variables in `:root {}`
                                   
                                    - ## Governance Notes
                                   
                                    - - G-7 (Systemic Crisis Override) cannot be bypassed even in Permissive mode
                                      - - G-3 (Facilitator Authorization) required before session export
                                        - - DR-1 through DR-25 are illustrative placeholders
                                          - - No PII persisted  session data in browser memory and exported JSON only
                                           
                                            - ## License
                                           
                                            - Prototype  CGS Human Capital Navigator (c) 2026. For authorized organizational use only.
