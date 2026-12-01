<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.
<!-- LOVABLE:END -->

## Design skills (`.claude/skills`)
Projeto: rede social de cinema (TanStack Start, Tailwind 4, shadcn, Motion, Lenis). Use:
- `impeccable` — redesenho, polish e animação de telas. Rode `scripts/impeccable context` só quando for usar; o launcher baixa um binário na primeira execução.
- `ui-ux-pro-max` — paletas, tipografia e padrões de UX (busca local, offline).
- `improve-ui` — auditoria somente leitura antes de mexer na UI.
- `fixing-motion-performance` — sempre que adicionar animação/scroll (Lenis, Motion).
- `fixing-accessibility` — formulários, diálogos e swipe (descobrir).
- `fixing-metadata` — SEO e Open Graph do `__root.tsx`.
Respeitar `prefers-reduced-motion` em todo efeito novo.
