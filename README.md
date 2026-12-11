# NestTuner

NestTuner é o afinador profissional do ecossistema MillionsNest.

- Domínio oficial único: https://nesttuner.millionsnest.com
- Português: https://nesttuner.millionsnest.com/pt/
- English: https://nesttuner.millionsnest.com/en/
- Español: https://nesttuner.millionsnest.com/es/
- Sem cadastro para afinar.
- Processamento de áudio local no dispositivo.
- Cromático, modo fino, corda fixa, presets, A4, som de referência e modo Palco.
- Uma única base de código para todos os idiomas e para a integração com o MusicScale.

Os antigos endereços `afinador.millionsnest.com` e `tuner.millionsnest.com` existem apenas como redirects 301 para o domínio canônico NestTuner e não são produtos ou páginas separados.

## Desenvolvimento

```bash
npm install
npm run dev
npm run check
```

A aplicação usa React + TypeScript + Vite. O motor DSP e a captura de áudio ficam separados da UI para permitir testes e integração segura.

## Autoridade comercial MillionsNest — leitura obrigatória

Antes de modificar preços, produtos, serviços, planos, promoções, vitrine, orçamento, checkout ou atendimento comercial, leia a [norma comercial permanente do Hub](https://github.com/prdanielcunha/millionsnest/blob/main/docs/ECOSYSTEM_COMMERCIAL_CATALOG_STANDARD.md). Preserve a experiência pública gratuita, sem cadastro, com áudio local. Esta norma NÃO autoriza adicionar Firebase Auth, Firestore, billing ou dependência de Hub ao afinador público. Se no futuro houver oferta comercial expressamente aprovada, coordene o contrato central antes de implementar; não existe migração dinâmica certificada.

Não crie tabelas comerciais paralelas. Preserve contratos existentes, regras de segurança e release deste repositório; valide a fonte vigente e a paridade dos canais. Esta diretriz não autoriza novas cobranças ou mudanças de infraestrutura.
