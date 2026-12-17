# NestTuner: guia de continuidade

Retrato documental de 17/12/2026. O [README](../README.md) e os documentos do produto continuam canônicos. Este guia não certifica publicação em produção nem completa lacunas sem fonte.

## Produto e limites
Afinador público, sem cadastro e com processamento de áudio no dispositivo. Uma base para PT/EN/ES. Preserve modo cromático, fino, presets, A4 e referência conforme o README.

## Fontes e estado
O [README](../README.md) define domínio, idiomas e contrato sem Firebase Auth, Firestore ou billing no afinador público. Teste o microfone no dispositivo antes de afirmar compatibilidade plena.

## Próximo passo e aceite
Confira calibração e permissão de microfone, troca de idioma e recusa de permissão; prove que o fluxo central não envia áudio e permanece utilizável conforme o contrato vigente.

## Como trabalhar
Leia o AGENTS, confirme a implementação e os testes do módulo e faça a menor alteração necessária. Diferencie planejado, integrado, publicado e validado no ambiente real. Não copie segredos ou dados privados para a documentação. Não altere release, cobrança ou integrações sem escopo explícito.
