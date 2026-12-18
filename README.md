# Lab 24 - Lab 187 - Trabalhando com o AWS CloudTrail

Documentação do laboratório prático **Trabalhando com o AWS CloudTrail**, realizado durante o programa **AWS re/Start** em parceria com a **Escola da Nuvem**.

## 1. Problema / Contexto

Após a ativação do registro de auditoria na conta AWS, o site institucional do **Café Web Server** foi invadido e teve suas imagens substituídas. Além da alteração visual, uma nova regra foi adicionada ao Security Group da instância EC2 liberando acesso SSH (porta `22`) para qualquer origem (`0.0.0.0/0`).

O desafio deste laboratório foi investigar os registros do **AWS CloudTrail** para identificar a origem da brecha, expulsar o invasor do sistema operacional Linux, restaurar o site e endurecer as configurações de acesso da conta e da instância.

## 2. Objetivo

Configurar uma trilha do **AWS CloudTrail** com armazenamento criptografado no **Amazon S3**, investigar incidentes de segurança utilizando **grep/AWS CLI** e **Amazon Athena**, remover o usuário malicioso tanto no Linux quanto no **AWS IAM** e reforçar a segurança do **SSH** e do **Security Group**.

## 3. Solução

A investigação e a resposta ao incidente foram executadas em quatro etapas:

- **Auditoria e Coleta de Logs (`AWS CloudTrail` + `Amazon S3`):** Criação da trilha multi-região `monitor` gravando eventos no bucket `monitoring1707` com criptografia via AWS KMS.
- **Investigação via Terminal e SQL (`grep`, `AWS CLI` e `Amazon Athena`):** Download e análise dos arquivos `.json.gz` do CloudTrail, consultas com `aws cloudtrail lookup-events` e criação de tabela no Amazon Athena (`cloudtrail_logs_monitoring1707`) para filtrar eventos de `ec2.amazonaws.com` e rastrear modificações no Security Group.
- **Contenção e Remediação no Linux (`Amazon EC2`):** Encerramento dos processos ativos do `chaos-user` (`kill -9`), exclusão da conta invasora (`userdel -r`), revisão de `/etc/passwd`, desativação de login por senha no `/etc/ssh/sshd_config`, reinício do `sshd` e restauração da imagem legítima `Coffee-and-Pastries.jpg`.
- **Limpeza de Acessos na Nuvem (`AWS IAM` e `Security Group`):** Remoção da regra `0.0.0.0/0` na porta `22` do Security Group (mantendo apenas o IP autorizado `/32`) e exclusão do usuário IAM `chaos`.

## 4. Ferramentas

- **AWS CloudTrail:** Trilha `monitor` registrando chamadas de API e eventos de gerenciamento da conta.
- **Amazon S3 e AWS KMS:** Armazenamento criptografado dos logs no bucket `monitoring1707`.
- **Amazon Athena:** Consultas SQL sobre `cloudtrail_logs_monitoring1707` para investigação rápida de logs JSON.
- **Amazon EC2 e SSH (Linux):** Diagnóstico de sessões, `userdel`, ajuste de `sshd_config` e restauração do site Apache.
- **AWS IAM e AWS CLI:** Exclusão do usuário invasor `chaos` e consulta de eventos via `lookup-events`.

## 5. Resultado

O incidente foi totalmente contido e documentado:
- A trilha `monitor` permaneceu ativa gravando logs multi-região no bucket `monitoring1707`.
- A consulta SQL no Amazon Athena sobre `cloudtrail_logs_monitoring1707` retornou 8 eventos de segurança de `ec2.amazonaws.com`, incluindo `RevokeSecurityGroupIngress` no grupo `sg-01f1597d9b33b527e`.
- Os processos ativos do invasor (`PID 38431` e `PID 38440`) foram encerrados, a conta `chaos-user` foi removida, o `sshd` passou a bloquear autenticação por senha e a página do Café voltou a exibir as imagens originais.

### Evidências

#### Trilha monitor ativa no AWS CloudTrail e vinculada ao bucket S3 monitoring1707
![Trilha monitor no AWS CloudTrail](images/01_cloudtrail_trail_and_sg_breach.png)

#### Consulta SQL no Amazon Athena filtrando eventos de segurança de ec2.amazonaws.com
![Consulta SQL no Amazon Athena](images/02_athena_investigation_query.png)

#### Remediação na instância EC2: remoção do chaos-user, hardening do SSH e restauração da imagem
![Terminal SSH mostrando remediação na EC2](images/03_ec2_remediation_ssh_and_userdel.png)

#### Site do Café restaurado com as imagens originais
![Site do Café restaurado](images/04_cafe_site_restored_and_iam_cleanup.png)

## 6. Aprendizados

- **Processos filhos ao remover usuários Linux:** Ao rodar `userdel -r chaos-user`, um primeiro `kill -9` no processo principal pode revelar um novo processo da sessão (`sshd-session`). Conferir com `ps -u chaos-user` antes de repetir o `kill` e o `userdel` resolve o bloqueio de forma limpa.
- **Athena facilita investigações em larga escala:** Consultar logs compactados do CloudTrail diretamente no S3 com SQL (`SELECT ... WHERE eventsource = 'ec2.amazonaws.com'`) é muito mais rápido e legível do que baixar e filtrar arquivos JSON manualmente com `grep`.
- **Defesa em profundidade:** Além de remover o usuário invasor, é essencial revogar a regra permissiva `0.0.0.0/0` no Security Group, desabilitar `PasswordAuthentication yes` no SSH e excluir o usuário IAM comprometido.

## 7. Conteúdos Interativos

Acesse a [página do laboratório](https://brunogacarvalho.github.io/lab-187-trabalhando-com-aws-cloudtrail/) para revisar os principais conceitos por meio de 8 flashcards interativos.

## 8. Créditos

Laboratório realizado durante a formação em Computação em Nuvem (AWS re/Start) da **Escola da Nuvem**.

- Professor: [Raphael Ohlsen](https://br.linkedin.com/in/raphael-ohlsen)
- Instituição: [Escola da Nuvem](https://escoladanuvem.org/) | [LinkedIn da Escola da Nuvem](https://www.linkedin.com/school/escola-da-nuvem/)

Laboratório realizado como parte da formação em Computação em Nuvem AWS.
