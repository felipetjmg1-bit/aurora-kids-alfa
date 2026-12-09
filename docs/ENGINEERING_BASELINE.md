# Baseline de engenharia: Aurora Kids Alfa

> Registro técnico baseado no estado descrito no repositório; não constitui certificação ou validação externa.

## Identificação e maturidade
- **Projeto:** Aurora Kids Alfa
- **Maturidade observada:** API de demonstração em desenvolvimento
- **Responsável:** Impulso Digital Soluções em IA
- **Repositório:** https://github.com/felipetjmg1-bit/aurora-kids-alfa

## Escopo verificável
API FastAPI aplica regra demonstrativa de idade/horário a perfil em memória. Não há bloqueio nativo de dispositivo, verificação externa de identidade ou painel parental implementado.

## Arquitetura observável
Python; FastAPI; regra local em memória.

## Instalação e execução
Use os comandos e versões do [README](../README.md) e do lockfile/manifests. Não substituir dependências ou inventar comandos sem validar no ambiente do projeto.

## Plano mínimo de validação
Testar limites de idade/horário, fuso horário, perfis inexistentes e concorrência; executar testes; documentar que o estado é volátil.

## Segurança, privacidade e limites
Projeto relacionado a menores: minimizar dados, não coletar identificadores reais; não apresentar a API como controle parental efetivo.

## Critérios para release
- [ ] Instalação limpa e build/testes reproduzidos.
- [ ] Fontes de dados, serviços externos e variáveis documentados.
- [ ] Dados simulados identificados na interface e na documentação.
- [ ] Acessibilidade, erros e limites testados.
- [ ] Changelog, versão e instruções de rollback atualizados.
- [ ] Evidências publicadas sem segredos ou dados sensíveis.

## Manutenção
Registrar alterações de arquitetura, comportamento e maturidade. Diferenciar planejamento, código implementado, testes executados e validação independente.
