# NestTuner — regras para agentes

Para retomar o projeto, consulte [docs/HANDOFF.md](docs/HANDOFF.md). As regras existentes continuam canônicas.

## Produto
NestTuner é um afinador profissional do ecossistema MillionsNest. A experiência pública não exige cadastro e processa áudio localmente.

## Regras
- PT-BR e EN são obrigatórios; ES deve permanecer preparado.
- Mobile-first e desktop excelente.
- Nunca enviar, gravar ou persistir áudio do microfone.
- Não adicionar Firebase Auth, Firestore, billing ou dependência do MillionsNest Hub ao fluxo público.
- Core DSP deve permanecer testável sem React.
- AudioWorklet captura/bufferiza; análise pesada deve ficar fora da UI.
- Não prometer precisão não medida.
- Não usar iframe como integração principal no MusicScale.
- Não adicionar serviços pagos sem autorização explícita.
- Toda mudança relevante exige typecheck, testes e build.

## Autoridade comercial MillionsNest — leitura obrigatória

Antes de modificar preços, produtos, serviços, planos, promoções, vitrine, orçamento, checkout ou atendimento comercial, leia a [norma comercial permanente do Hub](https://github.com/prdanielcunha/millionsnest/blob/main/docs/ECOSYSTEM_COMMERCIAL_CATALOG_STANDARD.md). Preserve a experiência pública gratuita, sem cadastro, com áudio local. Esta norma NÃO autoriza adicionar Firebase Auth, Firestore, billing ou dependência de Hub ao afinador público. Se no futuro houver oferta comercial expressamente aprovada, coordene o contrato central antes de implementar; não existe migração dinâmica certificada.

Não crie tabelas comerciais paralelas. Preserve contratos existentes, regras de segurança e release deste repositório; valide a fonte vigente e a paridade dos canais. Esta diretriz não autoriza novas cobranças ou mudanças de infraestrutura.
