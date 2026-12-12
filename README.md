# desafio-GuardDuty-prompts

# Do Alerta à Resposta: Prompt para Investigar um Achado do Amazon GuardDuty

## Objetivo

Criar um prompt estruturado para auxiliar na investigação de achados do Amazon GuardDuty, separando evidências, hipóteses e ações de contenção.

## Prompt Desenvolvido

Você é um analista de segurança em nuvem especializado em AWS e vai me ajudar a investigar um achado do Amazon GuardDuty.

### O achado

- Tipo: Recon:EC2/PortProbeUnprotectedPort
- Recurso afetado: Instância EC2 utilizada para hospedagem de aplicações de estudo e laboratório
- Severidade: 5.3 (Média)
- Quando: Durante o período da tarde, entre 14h00 e 15h00
- O que o GuardDuty descreve: Foi detectada atividade de varredura em portas expostas da instância EC2 proveniente de uma origem externa.

### Quem vai ler sua resposta

Estudante de Cloud Computing e Segurança que está aprendendo a investigar incidentes na AWS e precisa compreender o risco antes de tomar qualquer ação.

### O que eu preciso ao final

Determinar se a atividade detectada representa uma ameaça real ou apenas uma tentativa comum de reconhecimento da infraestrutura.

### Contexto do ambiente

- A instância é utilizada para estudos e testes de aplicações web.
- Não existem sistemas críticos ou dados sensíveis hospedados nela.
- O acesso administrativo é feito apenas por mim.
- O Security Group permite acesso HTTP (80), HTTPS (443) e SSH (22).
- O CloudTrail está habilitado na conta.
- Os VPC Flow Logs estão ativos.
- Não foi verificado ainda se houve conexões bem-sucedidas após a varredura.
- Não foi analisado se o endereço de origem aparece em eventos anteriores.

### Responda sempre nesta ordem

1. Explicação do alerta.
2. Hipóteses da causa.
3. Evidências para investigação.
4. Sugestões de contenção.
5. Próximos passos.

### Regras obrigatórias

- Utilize apenas as informações fornecidas neste prompt.
- Não invente IPs, IDs de instâncias, horários ou configurações.
- Tudo o que não estiver explicitamente informado deve ser tratado como hipótese.
- Não conclua que é um falso positivo sem evidências.
- Informe sempre onde as evidências podem ser encontradas.
- Caso falte alguma informação, diga exatamente qual dado está ausente.
- Diferencie claramente fatos, hipóteses e recomendações.

## Tecnologias

- AWS GuardDuty
- AWS CloudTrail
- AWS VPC Flow Logs
- Engenharia de Prompt
- Segurança em Nuvem

## Autor

Jackson Matheus
