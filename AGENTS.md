# mistral-mcp

Serveur MCP (stdio et Streamable HTTP) au-dessus de l'API Mistral, centré sur le traitement de documents. Le profil `core`, par défaut, expose six outils ; le reste de l'API passe par des profils explicites. Avant de changer la surface d'outils, lire CONTRIBUTING.md (validations, releases) et MIGRATION.md (passage 0.11 → 1.0.0).

## Commandes

- `npm run check:release` : lint, build, tests unit, contract et stdio, smoke test du tarball. Aucun appel Mistral. C'est la validation complète avant de dire qu'un changement est terminé.
- `npm run lint` (tsc sur src et tests), `npm run build`, `npm run test:unit`, `npm run test:contract`.
- `npm run test:stdio` (et `npm test`, qui l'inclut) lance `dist/index.js` : faire `npm run build` avant, sinon on teste l'ancien build.
- `npm run test:live` et `npm run eval:docs` appellent la vraie API et demandent `MISTRAL_API_KEY` et du quota. Ne pas activer de facturation pour un test sans l'accord du titulaire du compte.
- `npm run fixtures:generate` régénère le corpus synthétique ; `npm run inspector` ouvre MCP Inspector sur `dist/index.js`.

## Protocole MCP

- Le serveur sert la spec 2026-07-28 et le handshake 2025 depuis les mêmes enregistrements. Les deux ères restent servies, car la plupart des clients diffusés parlent encore 2025 ; `test/stdio/protocol-eras.test.ts` le vérifie.
- Utiliser l'API haut niveau `McpServer` (`registerTool`, `registerResource`, `registerPrompt`) de `@modelcontextprotocol/server`, pas le `Server` bas niveau. Les transports reçoivent une factory, pas une instance : c'est le SDK qui choisit l'ère.
- `@modelcontextprotocol/sdk` v1 n'est qu'une devDependency, le client 2025 des tests de compatibilité ; `src/` ne l'importe pas.
- Ne pas wrapper les endpoints Mistral dépréciés (fine-tuning v1, anciens agents).

## Contrat des outils

- Chaque outil déclare `outputSchema` et des `annotations` complètes (`title`, `readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`). Il renvoie `content[]` (texte lisible pour les anciens clients) et `structuredContent` conforme à `outputSchema`. `test/contract/` le vérifie pour tous les outils.
- Une erreur d'API est renvoyée avec `errorResult()` (`isError: true`), pas levée, pour que le LLM appelant puisse se corriger.
- Le profil d'un outil se déclare dans `TOOL_FAMILIES` (`src/profile.ts`) et nulle part ailleurs ; `mistral://capabilities` en est la projection.
- Un nouvel outil arrive avec au moins un test unit, un test contract et un test live. Il n'entre dans `core` qu'avec un cas d'usage concret.
- SemVer : patch pour un correctif, minor pour un nouvel outil, ressource ou prompt, major pour un renommage, une suppression ou un changement de signature d'outil.

## Zod et SDK Mistral

- Les schémas zod sont la source de vérité des entrées : pas de `z.any()` ni de `as any`. Un type Mistral non exporté se reconstruit en zod. Mettre `.describe()` sur chaque champ utilisateur : les LLM clients le lisent.
- En zod 4, `.default()` porte sur le type de sortie. Pour un objet dont les champs ont leurs propres défauts, utiliser `.prefault({})`.
- Pas de `z.enum` fermé sur des valeurs que Mistral fait évoluer, comme les identifiants de modèles : un build ancien rejetterait un modèle valide et `MISTRAL_BASE_URL` deviendrait inutilisable. Chaîne libre, valeurs connues dans `.describe()`.
- Tout client Mistral utilise `MISTRAL_RETRY_CONFIG` et `MISTRAL_TIMEOUT_MS` de `src/shared.ts`. Si `maxElapsedTime` change, garder `testTimeout` de `vitest.config.ts` au-dessus.

## Pièges et contraintes

- stdout est réservé au JSON-RPC en stdio : les logs passent par `console.error`.
- Les modules n'ont pas d'effet à l'import ; le client Mistral est créé dans `src/index.ts` seulement.
- Dépendances runtime limitées à `@modelcontextprotocol/server`, `@mistralai/mistralai` et `zod`. En ajouter une demande l'accord du propriétaire ; c'est pour cela que l'adaptateur `node:http` de `src/transport.ts` est écrit à la main.
- La clé API et le contenu des documents ne vont pas dans les logs. Le cache d'extraction contient des données personnelles. Toute nouvelle variable d'environnement est documentée dans `.env.example`.
- `test/fixtures/` ne contient que des documents inventés, publiables.
- Un test live appelle la vraie API, sans mock. Un test sauté (`skipIf`) ou bloqué par le quota ne prouve rien : le dire, ne pas le compter comme réussi. Un job CI qui sauterait tout faute de secret doit échouer (voir `live.yml`).

## Documentation et langues

- Langues du projet : français et anglais seulement (prompts, docs, commentaires, messages d'erreur). README.md (anglais) est la référence, README.fr.md le suit.
- README, docs et CHANGELOG ne décrivent que ce qui est livré et testé. Un seuil ou une précision non mesurés avec `npm run eval:docs` sont présentés comme non mesurés.
- CHANGELOG.md suit Keep a Changelog ; l'historique ne va pas dans les commentaires du code.
- Release : suivre la section Releases de CONTRIBUTING.md (versions alignées entre package, serveur, registre, plugin et docs).

## Références

- Spec MCP : https://modelcontextprotocol.io/specification/2026-07-28/
- API Mistral : https://docs.mistral.ai/api/ ; SDK TypeScript : https://github.com/mistralai/client-ts
