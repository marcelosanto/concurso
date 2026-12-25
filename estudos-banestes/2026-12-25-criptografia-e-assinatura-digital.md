# Criptografia e Assinatura Digital
**Data:** 25/12/2026 | **Eixo:** Informática e Segurança Digital

## 1. DIAGNÓSTICO DO FOCO (Tema escolhido, Justificativa da escolha focada na FCC/Banestes e 4 Subtópicos)
- **Tema escolhido:** Criptografia e Assinatura Digital.
- **Justificativa da escolha:** A banca Fundação Carlos Chagas (FCC) tem elevado o nível de cobrança em Segurança Digital para concursos bancários, priorizando conceitos fundamentais da criptografia simétrica e assimétrica, além de garantir a tríade da segurança por meio da assinatura digital e funções hash. Para o Banestes, proteger dados de transações e clientes é essencial, tornando este tema altamente provável na prova.
- **4 Subtópicos:**
  1. Criptografia Simétrica (Chave Única)
  2. Criptografia Assimétrica (Par de Chaves: Pública e Privada)
  3. Funções HASH e Integridade
  4. Assinatura Digital e Certificação Digital (ICP-Brasil)

## 2. MATERIAL DE ESTUDO (1. Conceitos essenciais; 2. Regras, classificações e exceções; 3. Exemplos práticos curtos; 4. Alertas de pegadinhas típicas da FCC; 5. Mnemônicos ou regras de retenção rápida)
1. **Conceitos essenciais:** A criptografia visa transformar dados legíveis (texto claro) em ilegíveis (texto cifrado) por meio de algoritmos e chaves matematicas. A **Assinatura Digital** garante a autoria, integridade e o não-repúdio de um documento digital.
2. **Regras, classificações e exceções:**
   - *Simétrica:* Usa a **mesma chave** para cifrar e decifrar. Exs: AES, DES, 3DES, RC4. *Vantagem:* Rápida. *Desvantagem:* Problema na troca segura da chave.
   - *Assimétrica:* Usa um **par de chaves** matematicamente relacionadas (Chave Pública para cifrar e Chave Privada para decifrar, ou vice-versa). Exs: RSA, ECC. *Vantagem:* Resolve o problema da troca de chaves e permite o não-repúdio. *Desvantagem:* Mais lenta.
   - *Hash:* Função matemática unidirecional (não reversível) que gera um resumo de tamanho fixo de um arquivo. Garante a **integridade**.
   - *Assinatura Digital:* O remetente cifra o **resumo Hash** do documento usando a sua própria **Chave Privada**.
3. **Exemplos práticos curtos:**
   - *Cenário 1:* O Banestes envia um arquivo criptografado usando o algoritmo AES. Trata-se de criptografia simétrica.
   - *Cenário 2:* Um cliente assina um contrato de empréstimo digital usando sua chave privada. Qualquer alteração mínima no contrato mudará o código Hash, invalidando a assinatura digital.
4. **Alertas de pegadinhas típicas da FCC:**
   - A FCC adora inverter os papéis das chaves na Assinatura Digital: quem **assina** usa a chave **privada** (sigilo do remetente); quem **verifica** a assinatura usa a chave **pública**.
   - Cuidado com pegadinhas que dizem que a criptografia simétrica garante autenticidade sozinha. Sem MAC (Message Authentication Code) ou assinatura, a simétrica garante apenas a confidencialidade.
5. **Mnemônicos ou regras de retenção rápida:**
   - **"Privada para Assinar / Pública para Verificar"**.
   - **"SIMétrica = SOzinha a mesma chave"**.

## 3. SIMULADO FCC – 5 QUESTÕES (5 questões completas estilo FCC com alternativas de A a E e o Gabarito Comentado ao final).

**Questão 1**
No contexto da segurança da informação em uma instituição financeira, a utilização de mecanismos criptográficos é fundamental. Assinale a alternativa que apresenta corretamente uma característica da criptografia simétrica.
A) Utiliza um par de chaves, sendo uma pública e outra privada, para realizar a cifração e a decifração.
B) Utiliza a mesma chave tanto para cifrar quanto para decifrar a mensagem, exigindo um canal seguro para a troca prévia dessa chave.
C) Garante obrigatoriamente o não-repúdio de forma nativa e isolada, sem necessidade de funções adicionais.
D) É computacionalmente muito mais lenta do que a criptografia assimétrica, sendo inviável para grandes volumes de dados.
E) Permite que a chave pública seja utilizada para cifrar e a chave privada para decifrar exclusivamente.

**Questão 2**
Para garantir a integridade, a autenticidade e o não-repúdio em documentos digitais enviados por clientes, o Banestes implementou o uso de assinaturas digitais baseadas em criptografia assimétrica. Para assinar um documento digital, o remetente deve utilizar:
A) A chave pública do destinatário.
B) A chave pública do próprio remetente.
C) A chave privada do destinatário.
D) A chave privada do próprio remetente.
E) Uma chave simétrica compartilhada com a autoridade certificadora.

**Questão 3**
As funções Hash são amplamente utilizadas em segurança da computação. Sobre essas funções, é correto afirmar que:
A) Permitem recuperar o texto original (texto claro) a partir do resumo gerado (Hash), desde que se possua a chave correta.
B) São algoritmos simétricos que geram textos cifrados de tamanho variável dependendo do tamanho da entrada.
C) Garantem o requisito de confidencialidade dos dados armazenados em bancos de dados corporativos.
D) Transformam uma entrada de tamanho arbitrário em uma saída de tamanho fixo, sendo irreversíveis.
E) Utilizam o par de chaves assimétricas para garantir a troca segura de mensagens curtas.

**Questão 4**
A infraestrutura de chaves públicas (ICP-Brasil) viabiliza a emissão de certificados digitais que associam uma entidade a uma chave pública. No processo de verificação de uma assinatura digital de um documento recebido, o receptor utiliza:
A) A chave privada do receptor para descriptografar o documento.
B) A chave pública do remetente para verificar a assinatura gerada pela chave privada daquele.
C) A chave simétrica negociada na sessão TLS/SSL.
D) A chave privada do remetente para validar a integridade do canal.
E) A função Hash reversível do sistema operacional.

**Questão 5**
Um técnico bancário precisa explicar a um cliente a diferença entre confidencialidade e integridade no envio de arquivos sigilosos. Assinale a opção que descreve adequadamente o mecanismo voltado primariamente para garantir a **integridade**:
A) Criptografia AES em modo CBC.
B) Função de resumo criptográfico (Hash).
C) Criptografia RSA com chave de 2048 bits.
D) Protocolo HTTPS com autenticação mútua.
E) Certificado digital ICP-Brasil do tipo A3.

---

**GABARITO COMENTADO**

* **Questão 1: Alternativa B.**
*Comentário:* A criptografia simétrica utiliza uma única chave compartilhada para cifrar e decifrar. A principal dificuldade é a troca segura dessa chave. A alternativa A descreve a assimétrica; a C está incorreta pois a simétrica pura não garante não-repúdio; a D inverte a velocidade (a simétrica é muito mais rápida); a E descreve a assimétrica.

* **Questão 2: Alternativa D.**
*Comentário:* Regra de ouro da assinatura digital: quem assina (remetente) usa a sua própria chave PRIVADA. Quem valida a assinatura usa a chave pública do remetente.

* **Questão 3: Alternativa D.**
*Comentário:* Funções Hash (como SHA-256) pegam uma entrada de qualquer tamanho e geram uma saída (resumo) de tamanho fixo. Elas são unidirecionais (irreversíveis), ou seja, não é possível recuperar o texto original a partir do Hash.

* **Questão 4: Alternativa B.**
*Comentário:* Para verificar a assinatura digital, o receptor utiliza a chave pública do remetente. Se a decodificação da assinatura for bem-sucedida com aquela chave pública, prova-se que foi gerada pela chave privada correspondente daquele remetente.

* **Questão 5: Alternativa B.**
*Comentário:* A função Hash é o mecanismo fundamental para garantir a integridade (verificar se o arquivo foi alterado), pois qualquer modificação mínima no arquivo altera completamente o valor do Hash gerado.