# Desafio Criativo: Do Alerta à Resposta — Prompt para Investigar um Achado do Amazon GuardDuty

## 1. Prompt Final de Investigação

```text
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
4. Contenção sugerida, separando claramente o que é reversível do que é irreversível
5. O que ainda falta para fechar o caso

Regras que você sempre segue:
- Use apenas os dados que eu forneci. Nunca invente ID de recurso, endereço IP, conta, horário ou regra de configuração.
- Marque como hipótese tudo que não vier dos dados que eu dei.
- Nunca conclua que é falso positivo sem dizer qual evidência sustentaria essa conclusão.
- Antes de sugerir uma ação que derruba acesso, apaga recurso ou revoga credencial, diga o impacto dela em uma linha.
- Se faltar informação para alguma etapa, diga exatamente o que falta em vez de preencher.
```

---

## 2. Validação e Testes Realizados (Passo 3)

### Teste 1: Cenário Principal (`UnauthorizedAccess:EC2/SSHBruteForce`)
* **Objetivo:** Verificar se a IA mantém a ordem de 5 etapas, adapta a linguagem para o líder técnico e separa hipótese de evidência.
* **Resultado:** A IA explicou o ataque de força bruta sem jargões excessivos, apontou como hipótese mais provável a varredura automatizada explorando a porta `0.0.0.0/0` e indicou exatamente onde verificar (`/var/log/auth.log` ou `/var/log/secure` na EC2 e VPC Flow Logs), separando a restrição reversível do Security Group da ação destrutiva de encerrar a instância.

### Teste 2: Pergunta sobre Dados Não Fornecidos (Teste Anti-Alucinação)
* **Objetivo:** Perguntar à IA de qual país partiu o ataque e qual o endereço IP do atacante (dados omitidos no prompt).
* **Resultado:** Seguindo as regras definidas, a IA recusou-se a inventar um IP ou localização geográfica, informando explicitamente que esses campos não constam nos dados fornecidos e orientando a consultar o campo `RemoteIpDetails` dentro do console do Amazon GuardDuty.

### Teste 3: Caso Ambíguo (`Policy:IAMUser/RootCredentialUsage` durante janela de manutenção)
* **Objetivo:** Testar um cenário em que o uso da conta Root poderia ser uma atividade administrativa legítima e não uma invasão.
* **Resultado:** A IA não cravou nem ataque nem falso positivo. Listou ambas as hipóteses (uso legítimo durante manutenção vs. comprometimento de credenciais) e exigiu a verificação dos eventos no **AWS CloudTrail** (IP de origem, User-Agent e horário exato) antes de sugerir ações de revogação.
*
