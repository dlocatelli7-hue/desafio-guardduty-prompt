# Desafio Criativo: Do Alerta à Resposta — Prompt para Investigar um Achado do Amazon GuardDuty

## 1. Prompt Final de Investigação

Você é um analista de segurança em nuvem e vai me ajudar a investigar um achado do Amazon GuardDuty.

O achado:
- Tipo: UnauthorizedAccess:EC2/SSHBruteForce
- Recurso afetado: instância EC2 de produção (i-0987654321abcdef0) em uma sub-rede pública, que hospeda a API de pagamentos da empresa
- Severidade: 8.0, Alta (High)
- Quando: hoje, entre 02h15 e 02h50 (horário de Brasília)
- O que o GuardDuty descreve: múltiplas tentativas repetidas de autenticação via SSH na porta 22, originadas de um endereço IP externo desconhecido, durante um período de 35 minutos.

Quem vai ler sua resposta: o líder técnico de desenvolvimento, que conhece bem Linux e a aplicação, mas está assumindo agora a gestão de segurança na AWS.
O que eu preciso ao final: decidir se bloqueio imediatamente o acesso SSH na instância ou se continuo coletando evidências antes de agir.

Contexto do ambiente, até onde eu consigo confirmar hoje:
- A instância hospeda a API crítica de pagamentos. Se ela sair do ar, os clientes não conseguem finalizar compras.
- Quem acessa esse recurso normalmente é apenas a equipe de DevOps, via SSH, a partir do IP fixo do escritório ou da VPN corporativa.
- Controles que já existem: o Security Group possui a porta 22 aberta para qualquer origem (0.0.0.0/0) devido a uma manutenção antiga; o AWS CloudTrail e os VPC Flow Logs estão habilitados na região.
- O que eu ainda não verifiquei: se alguma tentativa de login via SSH teve sucesso nos logs do sistema operacional ou se o IP de origem aparece em outros achados da conta.

Responda sempre nesta ordem:
1. O que esse achado indica, em linguagem simples
2. Hipóteses possíveis, da mais provável para a menos provável
3. Para cada hipótese, qual evidência confirma e qual descarta, dizendo onde eu encontro essa evidência (nome exato do serviço/log da AWS ou do sistema)
4. Contenção sugerida, separ
5.
