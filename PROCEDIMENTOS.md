# Manual de Procedimentos Institucionais

*Collegium Veritatis — manual complementar ao Estatuto.*

> **Situação:** documento operacional atualizado em 30 de dezembro de 2026. Sua aplicação pressupõe a entrada em vigor do [Estatuto aprovado](ESTATUTO.md), conforme o [Registro de Aprovação e Implantação](APROVACAO_E_IMPLANTACAO.md). Nenhum procedimento deste manual pode alterar as competências, garantias, prazos ou quóruns estatutários. Os prazos operacionais recomendados, quando expressamente indicados como tais, não substituem prazos obrigatórios.

## Sumário

1. [Regras comuns e fórmulas](#1-regras-comuns-e-fórmulas)
2. [Instituição e atualização do Colégio Eleitoral](#2-instituição-e-atualização-do-colégio-eleitoral)
3. [Decretos Régios e demais atos](#3-decretos-régios-e-demais-atos)
4. [Designação e revogação sucessória](#4-designação-e-revogação-sucessória)
5. [Falecimento, abdicação e abertura da vacância](#5-falecimento-abdicação-e-abertura-da-vacância)
6. [Regência Provisória e investidura designativa](#6-regência-provisória-e-investidura-designativa)
7. [Eleição extraordinária](#7-eleição-extraordinária)
8. [Regência por Impedimento e impedimento permanente](#8-regência-por-impedimento-e-impedimento-permanente)
9. [Juízo de Destituição Monárquica](#9-juízo-de-destituição-monárquica)
10. [Controle de conformidade estatutária](#10-controle-de-conformidade-estatutária)
11. [Continuidade e custódia digital](#11-continuidade-e-custódia-digital)
12. [Formalização inicial e modelos de registro](#12-formalização-inicial-e-modelos-de-registro)

## 1. Regras comuns e fórmulas

**Fundamento:** Estatuto, arts. 41–48, 66–68 e 85–95.

### 1.1. Base de cálculo

- N = número total de eleitores habilitados e eficazes no início do procedimento, considerando as únicas exclusões supervenientes admitidas (falecimento e desligamento voluntário).
- A = número de integrantes habilitados do Conselho Administrativo.
- P = número de participantes efetivamente identificados na votação, sem identificar a escolha de cada um.
- V = número de votos válidos para fins de maioria eleitoral; votos brancos e nulos não compõem V.

Não se incluem no eleitorado o Monarca em exercício nem o titular cuja função cessou para o preenchimento da própria vacância. Para a eleição ordinária dos candidatos, todos os eleitores habilitados têm um voto, inclusive os candidatos que integrem o eleitorado. Candidatos e interessados diretos não conduzem a apuração.

| Operação | Fórmula | Exigência |
|---|---|---|
| Maioria absoluta de um órgão | floor(N / 2) + 1 (ou floor(A / 2) + 1) | Maior que a metade de todos os habilitados |
| Quórum de participação eleitoral | ceil(2 × N / 3) | P deve alcançar o mínimo |
| Eleição do Monarca | floor(V / 2) + 1 | Maioria dos votos válidos, após quórum regular |
| Requerimento por administradores | ceil(2 × A / 3) | Destituição, impedimento definitivo e controle de conformidade |
| Requerimento por eleitores | max(2, ceil(N / 3)) | Quando admissível, para instaurar procedimento de salvaguarda |
| Julgamento de impedimento permanente ou destituição | ceil(3 × N / 4) | Votos favoráveis, não mera presença; N deve ser pelo menos 3 |
| Controle de conformidade de decreto | ceil(2 × N / 3) | Votos favoráveis; N deve ser pelo menos 3 |

**Exemplos:**

| Eleitores habilitados (N) | Quórum | Votos favoráveis para destituição ou impedimento permanente | Votos favoráveis para controle de conformidade |
|---:|---:|---:|---:|
| 3 | 2 | 3 | 2 |
| 5 | 4 | 4 | 4 |
| 9 | 6 | 7 | 6 |
| 12 | 8 | 9 | 8 |
| 15 | 10 | 12 | 10 |

Em uma eleição com nove eleitores, seis participantes e cinco votos válidos (um branco), são necessários três votos para eleger o Monarca. Em uma destituição com os mesmos nove eleitores habilitados, são necessários **sete votos favoráveis**, independentemente de quantos compareceram ou se abstiveram.

A insuficiência de eleitores para um julgamento definitivo de salvaguarda não autoriza redução excepcional da maioria ou a inclusão discricionária de votantes. Deve-se preservar o estado anterior, encerrar ou adiar o procedimento inconclusivo e aguardar eventual recomposição legítima do eleitorado, sem prejuízo da Regência por Impedimento, se cabível.

### 1.2. Registro, instrução, sigilo e apuração

1. Registre o fato que desencadeia o procedimento, a norma aplicável, a data e o responsável por sua instauração.
2. Fixe a composição eleitoral eficaz no momento da instauração válida ou da abertura confirmada da vacância, observando a lista previamente registrada e as regras de exclusão.
3. Nos procedimentos de salvaguarda, constitua comissão imparcial pelo voto da maioria absoluta do Colégio Eleitoral. Recomenda-se que tenha três pessoas, quando viável, e que nenhuma tenha interesse direto no desfecho; se necessário, colaboradores neutros poderão auxiliar, sem votar por esse motivo.
4. Comunique objeto, etapas, prazos e meio de participação. Nos julgamentos de salvaguarda, assegure ciência do Monarca e oportunidade efetiva de manifestação ou defesa, com acesso aos elementos pertinentes e preservação de dados reservados.
5. Empregue meio de votação que autentique a elegibilidade e impeça votos múltiplos sem vincular a identidade do eleitor ao conteúdo do voto. Não use enquete pública ou reação em mensagem como voto secreto. Recomenda-se cédula anônima com controle separado de participação ou sistema com credenciais individuais de uso único e apuração segregada.
6. Separe a verificação de participação da urna ou da apuração. Não exponha a lista de quem votou em determinada opção. A comissão deve testar previamente a solução e verificar se o sistema não revela votos individuais aos operadores; se não puder oferecer sigilo suficiente, escolha outro meio.
7. Registre em ata o total de eleitores habilitados, participantes, votos válidos, brancos e nulos, resultado agregado, quórum e regra de aprovação. Identifique o eleito ou a decisão, quando aplicável.
8. Se houver irregularidade relevante, invalide a votação afetada, corrija o problema e repita-a, sem mudar regras ou o eleitorado. Se faltar quórum, não declare aprovação.
9. Comunique o resultado aos membros e arquive a ata verificável. Preserve apenas a documentação necessária ao controle da regularidade. Não publique informações pessoais sensíveis, credenciais, dados clínicos ou a escolha individual de eleitores.

Em comunidades pequenas, nenhum mecanismo garante anonimato absoluto contra inferências de terceiros; preserva-se o sigilo por desenho do procedimento e limitação dos dados publicados.

### 1.3. Não interferência e indisponibilidade do repositório

- Instaurado validamente um procedimento de salvaguarda, congelam-se seus eleitores. Não se permitem mudanças das regras aplicáveis, da comissão, da designação sucessória ou nomeações e destituições com finalidade de influenciar o resultado.
- A Regência e o Monarca não substituem a decisão reservada ao Colégio Eleitoral nem podem vetá-la.
- Se o repositório estiver inacessível, lavre ata datada e verificável, obtenha cópias sob guarda independente, comunique os membros pelos canais disponíveis e registre o documento no repositório quando restabelecido. Essa exceção visa atos urgentes de continuidade e salvaguarda, não dispensa as formalidades ordinárias de governo.

## 2. Instituição e atualização do Colégio Eleitoral

**Fundamento:** arts. 41–44, 68 e 94 do Estatuto.

1. Registre a composição administrativa e os membros elegíveis.
2. Identifique os membros reconhecidos por sua dedicação e contribuição. Os membros dessa categoria serão incluídos ou excluídos por decisão registrada da maioria absoluta do Conselho Administrativo, com fundamentação suficiente para evitar escolhas casuísticas.
3. Registre a lista com as datas de decisão e de eficácia. Não inclua o Monarca em exercício.
4. A lista inicial terá eficácia quando o Estatuto entrar em vigor. Alterações posteriores ocorrerão mediante registro e produzirão efeitos depois de trinta dias, inclusive as decorrentes de nomeações, destituições administrativas ou exclusões disciplinares. O falecimento e o desligamento voluntário têm efeito imediato.
5. Comunique a relação aos membros antes de qualquer procedimento. Não publique documentos de identificação pessoal nem dados reservados.
6. Quando ocorrer vacância ou for instaurado validamente um procedimento de salvaguarda, use a lista eficaz e congelada, não a lista apenas publicada ou ainda pendente. Durante o procedimento, alterações pendentes não adquirem eficácia para aquela deliberação.
7. Se não existir lista previamente constituída e eficaz, aplique o critério subsidiário: administradores e membros admitidos pelo menos trinta dias antes do fato desencadeador. Se forem menos de três, acrescente os demais membros admitidos antes desse fato, se houver, sempre observando as exclusões estatutárias.
8. Se existir lista eficaz com poucos eleitores, não use a regra subsidiária para ampliá-la de modo casuístico. Os procedimentos que exigem três eleitores para julgamento definitivo ficarão inconclusivos enquanto esse mínimo não puder ser legitimamente atendido.

**Condição:** a lista inicial e as alterações futuras não investem ninguém como Monarca; designam apenas pessoas habilitadas às competências eleitorais ou de salvaguarda.

## 3. Decretos Régios e demais atos

**Fundamento:** arts. 12–19, 79, 85–93 do Estatuto.

1. Identifique se há mera opinião, exercício administrativo delegado ou decisão oficial reservada ao Monarca.
2. Se for decisão oficial, verifique se sua matéria está compreendida em competência monárquica e não viola disposição inviolável.
3. Em um Decreto Régio, identifique número, data de promulgação, conteúdo expresso, data de entrada em vigor e autoria. Se altera regra estatutária alterável, cite a disposição alterada e sua nova redação.
4. Registre o ato no repositório oficial e comunique os membros. Os demais atos oficiais terão identificação, data, conteúdo expresso, autoria verificável e registro, respeitando sua natureza e requisitos próprios.
5. Quando necessário, atualize o documento normativo correspondente. Não faça a alteração por mera mensagem informal.
6. Se houver incompatibilidade com cláusula inviolável, aplique o procedimento de controle de conformidade (seção 10), sem pretender resolver a incompatibilidade por decreto posterior de ratificação.

**Condição:** opinião pessoal ou mensagem informal não é decreto, e a falta de oposição dos membros não supre as formalidades constitutivas da decisão.

### 3.1. Nomeação ordinária e renovação de cargos

**Fundamento:** arts. 12, III e parágrafo único; 16, VI; 18 e 79 do Estatuto.

1. O Monarca convida a pessoa para o cargo e apresenta suas atribuições, condições de exercício e eventual duração da vigência.
2. A pessoa manifesta aceitação expressa, preferencialmente mediante assinatura do Termo de Aceitação de Cargo. A aceitação, por si só, não investe o designado no cargo.
3. Após a aceitação, o Monarca formaliza o Ato de Nomeação mediante registro institucional, identificando o titular, o cargo, a autoria do ato, a data do registro e a data de eficácia. Para cargos de provimento ordinário, dispensa-se Decreto Régio individual; preservam-se os procedimentos especiais estatutários.
4. Para os cargos suportados pelo Praeco, utilize o comando de nomeação autorizado do Monarca. A governança privada registra a decisão e o bot publica a hierarquia e o histórico no repositório oficial, em [HIERARQUIA.md](HIERARQUIA.md) e [HISTORICO_NOMEACOES.md](HISTORICO_NOMEACOES.md). Não edite diretamente esses arquivos gerados automaticamente. Enquanto houver cargos ou informações exigidas não suportados pelo sistema, complemente o registro de forma identificada no repositório oficial, sem alterar manualmente as projeções automáticas.
5. Comunique a nomeação aos membros. Preserve o termo assinado e demais documentos pessoais em acesso restrito; o registro público deve conter apenas os elementos institucionais necessários.
6. Quando houver vigência definida nas normas ou no termo aplicável, registre seu início e término a partir da data de eficácia da nomeação. Ao fim do período, realize a avaliação prevista. Se houver aprovação e nova aceitação expressa, registre a renovação, observadas as condições estabelecidas, sem renovação automática quando esta estiver vedada.
7. O encerramento da vigência, a renúncia ou a destituição deve ser registrado oficialmente, distinguindo-se o encerramento do cargo de eventual medida disciplinar, que observará as normas próprias e o direito de defesa.

**Condição:** o termo comprova a aceitação; o registro formaliza a nomeação. Não se presume exercício do cargo antes de sua data de eficácia.

#### 3.1.1. Operação pelo Praeco e vigência dos cargos a termo

Os cargos de Conselheiro Editorial e de Organizador têm vigência de três meses civis, contados da data de eficácia do ato de nomeação ou da formalização da vigência de titular já nomeado. A data de término corresponde ao mesmo dia do terceiro mês subsequente ou, inexistindo esse dia, ao último dia do mês. A aplicação desse prazo aos dois cargos não altera a duração dos demais cargos institucionais.

| Finalidade | Comando reservado ao Monarca |
|---|---|
| Nomear Conselheiro Editorial | `!$nomina @membro editor` |
| Nomear Organizador | `!$nomina @membro organizador` |
| Formalizar vigência de titular já nomeado | `!$formaliza @membro editor [DD/MM/AAAA]` ou `!$formaliza @membro organizador [DD/MM/AAAA]` |
| Renovar vigência após seu término | `!$renova @membro editor` ou `!$renova @membro organizador` |
| Registrar exoneração ou encerramento do cargo | `!$amove @membro editor` ou `!$amove @membro organizador` |

Substitua `@membro` pela menção à pessoa e escolha o comando correspondente ao cargo. A data entre colchetes é opcional no comando de formalização: se omitida, será usada a data institucional corrente; se informada, deve corresponder à formalização documentada, não podendo preceder a nomeação registrada nem ser futura.

Para os titulares já nomeados que formalizarem a vigência em 30 de dezembro de 2026, após recebimento de seus termos assinados, registre a vigência de **30/12/2026 a 30/03/2027**. A nomeação original permanece no histórico e a formalização constitui registro distinto. Não atribua automaticamente vigência a titulares que ainda não tenham aceitado as novas condições.

A renovação exige avaliação administrativa favorável e assinatura de novo Termo de Aceitação de Cargo. O comando é utilizado após o término da vigência anterior e registra um novo período de três meses. Não há renovação automática. O Praeco sinaliza a vigência encerrada; a administração deve providenciar o encerramento ou a renovação expressa, conforme o caso. O encerramento ou exoneração do cargo não acarreta, por ação automática do bot, sanção disciplinar ou perda de acesso à comunidade. As contribuições e respectivas autorias serão preservadas.

O arquivo privado `GOVERNANCA.json` é a fonte dos registros; os arquivos públicos de hierarquia e histórico são sincronizados pelo Praeco. A operação destes comandos pressupõe a implantação da versão do bot que os suporta.

## 4. Designação e revogação sucessória

**Fundamento:** arts. 35–40 e 68 do Estatuto.

1. O Monarca, durante o exercício legítimo e efetivo da função, indica um membro elegível.
2. O indicado é consultado e manifesta aceitação expressa.
3. Formaliza-se o Ato de Designação Sucessória, identificando autor, designado, aceitação e data.
4. O ato é registrado e comunicado aos membros. O designado não recebe autoridade monárquica imediata.
5. Se o Monarca decidir mudar a escolha, registra a revogação ou a substituição e obtém a aceitação do novo designado. Não restaure automaticamente uma designação anterior se a última for revogada ou perder eficácia.
6. Instaurado validamente um procedimento de salvaguarda, não se modifica a designação sucessória até sua conclusão; atos de interferência praticados nesse período não serão reconhecidos.
7. Em caso de morte, abdicação ou impedimento permanente, consulte a última designação válida, aceita e não revogada, anterior à vacância. Em caso de destituição, ignore a designação para o preenchimento daquela vacância e realize eleição extraordinária.

## 5. Falecimento, abdicação e abertura da vacância

**Fundamento:** arts. 31–34, 39, 49–54 e 68 do Estatuto.

### 5.1. Falecimento

1. Ao receber notícia do possível falecimento, não transmita imediatamente o governo nem suponha que tenha ocorrido.
2. O Conselho Administrativo busca confirmação idônea, preservando a privacidade da família e a documentação eventualmente recebida.
3. Se não houver confirmação suficiente, mantenha a titularidade do Monarca. Se houver impossibilidade funcional fundamentada de exercer suas atribuições, avalie a Regência por Impedimento; não convoque eleição sucessória.
4. Confirmado o falecimento, registre a data conhecida do fato, a data de confirmação, a causa da vacância e as autoridades responsáveis. A autoridade pessoal do Monarca cessa desde o falecimento, não desde a lavratura da ata.
5. Reconheça a Regência Provisória e preserve os documentos, acessos e recursos institucionais.
6. Verifique a existência de designação sucessória regular e eficaz anterior à vacância.
7. Se houver sucessor válido, siga a seção 6. Na falta dele, siga a seção 7.

### 5.2. Abdicação

1. Verifique a autenticidade do Ato de Abdicação, a data de sua eficácia e seu registro.
2. Antes da data de eficácia, o Monarca mantém a titularidade, salvo outra causa estatutária de vacância.
3. Na data de eficácia, registre a vacância e inicie a Regência Provisória.
4. Verifique a designação válida e eficaz e siga a seção 6 ou 7.

### 5.3. Outras causas e concorrência de fatos

- Impedimento permanente definitivamente reconhecido: a decisão válida, registrada em ata, abre a vacância; segue-se a sucessão designativa se possível, ou eletiva se não houver designação eficaz.
- Destituição definitivamente aprovada: a decisão válida, registrada em ata, abre a vacância e impõe sucessão eletiva; o antigo Monarca não poderá candidatar-se nem votar para preencher a própria vacância. A designação anterior perde eficácia.
- Se sobrevier falecimento, abdicação eficaz ou outra causa de vacância antes de concluído um julgamento pessoal, registre a causa efetiva e siga sua via sucessória. Não se converte mera acusação ou a notícia de falecimento em destituição. Se a decisão definitiva de destituição anteceder o fato, sua causa e a via exclusivamente eletiva permanecem.
- A abdicação não impede a apuração autônoma de fatos nem a preservação de registros e recursos. O controle sobre atos que continuem a produzir efeitos pode prosseguir após a vacância.

| Causa efetivamente verificada | Sucessão designativa | Sucessão eletiva |
|---|---|---|
| Falecimento | Se designação válida e eficaz | Subsidiária |
| Abdicação | Se designação válida e eficaz | Subsidiária |
| Impedimento permanente | Se designação válida e eficaz | Subsidiária |
| Destituição | Vedada para a vacância resultante | Obrigatória |

## 6. Regência Provisória e investidura designativa

**Fundamento:** arts. 34–40, 49–54.

### 6.1. Constituição e limites da Regência Provisória

1. Confirmada a vacância, o Conselho Administrativo assume coletivamente a Regência, coordenado pelo Diretor; na sua ausência, pelos administradores mediante escolha de um coordenador.
2. Na impossibilidade de constituição pelo Conselho, o Colégio Eleitoral, por maioria absoluta dos habilitados, designa regentes temporários, sem lhes atribuir autoridade monárquica.
3. Registre os responsáveis, a causa da Regência e sua natureza provisória.
4. Preserve o governo ordinário, as questões urgentes, a regularidade da sucessão e o patrimônio institucional.
5. Não promulgue Decretos Régios, não altere o Estatuto, as regras sucessórias ou o eleitorado vigente, não reorganize substancialmente os órgãos e não destine patrimônio a terceiros indevidamente. São admissíveis medidas interinas estritamente necessárias à preservação e à investidura.
6. A Regência termina no ato formal de investidura, não por simples anúncio de um candidato ou do resultado eleitoral.

### 6.2. Reconhecimento do sucessor designado

1. Identifique a última designação válida, aceita e registrada antes da vacância e sua eventual revogação ou ineficácia.
2. Verifique se o designado está vivo, é membro, não renunciou e tem possibilidade de assumir. Não faça juízo político sobre sua conveniência.
3. Comunique-se com o designado e obtenha confirmação de disponibilidade. Na ausência de resposta, documente as tentativas de comunicação.
4. Se a disponibilidade for confirmada e os requisitos estiverem satisfeitos, a Regência realiza e registra a investidura sem demora injustificada.
5. Se houver renúncia, falecimento, perda da condição de membro, impossibilidade comprovada ou falta de confirmação após quinze dias de tentativas documentadas contados da abertura confirmada da vacância, a designação perde eficácia. Não restaure uma designação anterior. Realize a eleição extraordinária.
6. A Regência cessará com a investidura. Os Custódios executarão a seção 11.

## 7. Eleição extraordinária

**Fundamento:** arts. 41–48, 52, 63–68 e 85.

**Condições de abertura:** designação inexistente, inválida, revogada ou ineficaz na vacância ordinária; ou destituição excepcional definitivamente aprovada.

1. A Regência convoca o Colégio Eleitoral e fixa a lista eficaz anterior à vacância, conforme a seção 2.
2. Registre candidaturas de membros elegíveis que tenham aceitado expressamente a candidatura. O Monarca destituído não pode candidatar-se à eleição daquela vacância.
3. Comunique candidatos, regras da votação, data e meio de participação. Organize a apuração com pessoas não candidatas.
4. Realize votação secreta conforme a seção 1.
5. Calcule P e V. Se P < ceil(2N/3), a votação não é conclusiva. Se V = 0, ninguém pode obter maioria.
6. Calcule a maioria absoluta dos votos válidos: floor(V/2) + 1. Se um candidato alcançá-la, proclame-o eleito.
7. Se nenhum candidato alcançá-la, realize segundo turno com os dois mais votados. Em caso de empate que impeça determinar os dois classificados, realize votação adicional entre os empatados para definir a classificação.
8. Se persistir empate decisivo, ausência de maioria absoluta ou ausência de quórum, repita a votação de forma regular, podendo reabrir a apresentação de candidaturas quando necessário. A impossibilidade de conclusão não autoriza indicação unilateral nem redução de quórum.
9. Registre e comunique o resultado agregado. Confirme que o vencedor continua elegível e aceita assumir.
10. Realize a investidura. Se o eleito não puder assumir ou renunciar antes de ser investido, realize nova eleição, sem transferir automaticamente a função ao segundo colocado.
11. Encerre a Regência e execute a transição digital.

**Exemplo:** N = 12 e P = 9. O quórum de oito está satisfeito. Se houver oito votos válidos (um branco), será eleito quem obtiver pelo menos cinco. Uma distribuição de 4, 3 e 1 votos exige segundo turno.

Em todos os cenários inconclusivos, a Regência conserva poderes limitados. Não se presume a investidura do mais votado sem maioria nem a de qualquer administrador.

## 8. Regência por Impedimento e impedimento permanente

**Fundamento:** arts. 14, 31–34, 49–59, 66–68 e 85.

### 8.1. Impedimento temporário ou de duração incerta

1. Verifique se o Monarca consegue exercer suas atribuições essenciais, considerando formas adaptadas de comunicação e exercício. Um acidente, AVC, hospitalização, deficiência ou diagnóstico isolado não justifica conclusão de incapacidade funcional.
2. Se o Monarca voluntariamente registrar sua indisponibilidade, siga a declaração formal. Na falta desta, o Conselho Administrativo poderá instituir a Regência por Impedimento por dois terços de seus integrantes, diante de elementos suficientemente fundamentados. Se o Conselho não estiver disponível, poderá deliberar o Colégio Eleitoral por dois terços de seus eleitores habilitados.
3. Comunique a decisão ao Monarca e aos membros, resguardando dados pessoais e de saúde. Registre a causa funcional e os limites temporários da medida, não a documentação clínica em si.
4. Mantenha o Monarca como titular. A Regência exerce apenas os atos necessários à continuidade ordinária, nos limites estatutários. Não abra vacância, não nomeie sucessor nem inicie votação de sucessão por esse motivo.
5. Reavalie periodicamente a situação. Recomenda-se uma revisão a cada trinta dias, ou antes quando surgirem elementos novos, respeitando a disponibilidade e a privacidade da pessoa.
6. Havendo recuperação funcional verificada, registre a cessação da Regência e a retomada das funções. Se a recuperação estiver fundamentadamente controvertida, submeta a manutenção ou a cessação da medida ao Colégio Eleitoral, com aprovação de dois terços dos habilitados. Não use essa deliberação para declarar impedimento permanente. Se não houver deliberação conclusiva, preserve o estado provisório anterior e prossiga com a reavaliação fundamentada.

### 8.2. Avaliação da permanência

1. Observe ordinariamente o período de noventa dias desde a instituição da Regência por Impedimento; prorrogue se houver incerteza. Excepcional abreviação exige evidência idônea especialmente conclusiva e motivação expressa.
2. Reúna informações funcionais pertinentes, verificáveis e obtidas legitimamente, preferencialmente avaliações profissionais independentes quando disponíveis. Não exija que o Monarca ou sua família exponham publicamente prontuários, diagnósticos ou informações pessoais.
3. **Se a impossibilidade persistente de exercer a função não estiver suficientemente comprovada**, mantenha a Regência apenas enquanto indispensável, proceda a novas avaliações e não declare vacância.
4. **Se houver fundamento suficiente para a avaliação definitiva**, obtenha requerimento escrito de dois terços do Conselho Administrativo ou de um terço do Colégio Eleitoral, nunca menos de dois eleitores no segundo caso. Formalize a instauração e congele o eleitorado eficaz.
5. Constitua comissão imparcial. Dê ciência ao Monarca, oportunidade de manifestação ou defesa por meio acessível e, se autorizado por ele, por representante. A dificuldade de comunicação não equivale automaticamente a renúncia ou concordância.
6. A comissão reúne os elementos funcionais, registra a apreciação e apresenta relatório fundamentado sem divulgar dados clínicos desnecessários.
7. Realize votação de mérito secreta, observado o mínimo de três eleitores habilitados, participação de pelo menos dois terços e aprovação por ceil(3N/4) votos favoráveis.
8. **Se faltar quórum ou houver vício relevante**, repita a votação após correção. Se houver menos de três eleitores, não declare decisão definitiva.
9. **Se não for alcançada a maioria de três quartos em votação regular**, não abra vacância. Caso o impedimento temporário persista, mantenha a Regência por Impedimento; novos elementos relevantes poderão justificar reavaliação definitiva.
10. **Se aprovada a declaração definitiva**, lavre o Ato de Reconhecimento de Impedimento Permanente, registre a data da decisão e comunique a vacância. A Regência por Impedimento converte-se em Regência Provisória.
11. Verifique a designação sucessória nos termos da seção 6 ou, inexistindo designação válida, realize a eleição extraordinária (seção 7).

**Recuperação:** se ocorrer antes da decisão definitiva, encerre o procedimento de impedimento e reconheça a retomada quando verificada a recuperação funcional; se ocorrer após a vacância, não há restituição automática da função, ainda que nenhum sucessor tenha sido investido. O antigo titular poderá permanecer como membro, receber a dignidade honorífica de Monarca Emérito e voltar à função apenas por sucessão regular.

Este procedimento verifica a possibilidade de exercício de uma função interna da instituição; não pretende determinar a capacidade civil ou formular juízo médico.

## 9. Juízo de Destituição Monárquica

**Fundamento:** arts. 31–34, 60–68 e 85–90.

### 9.1. Admissibilidade e instauração

1. Identifique fatos concretos que, em tese, se enquadrem nos fundamentos do Estatuto: violação grave ou reiterada das cláusulas invioláveis, manipulação sucessória, apropriação indevida, destruição deliberada ou comprometimento grave e intencional dos acervos, perseguição abusiva ou obstrução deliberada dos mecanismos de fiscalização.
2. Não aceite impopularidade, divergência filosófica, escolha administrativa legítima ou mero desacordo como causa suficiente.
3. Apresente requerimento escrito, fundamentado, com acusações específicas e elementos disponíveis. Reúna adesão de dois terços dos administradores ou de um terço dos eleitores, em número não inferior a dois.
4. Verifique a validade formal do requerimento, sem prejulgar seu mérito. Se não satisfizer tais requisitos, solicite a correção ou não prossiga. Se for válido, registre a instauração e congele a lista eficaz.

### 9.2. Instrução e defesa

5. O Colégio Eleitoral, por maioria absoluta dos habilitados, designa comissão imparcial. Nenhum requerente, interessado direto na sucessão ou envolvido diretamente nos fatos poderá presidir a instrução ou a apuração.
6. A comissão apresenta ao Monarca as acusações, elementos pertinentes e prazo razoável para defesa; recomenda-se, em circunstâncias ordinárias, pelo menos sete dias corridos, com adaptação justificada às circunstâncias.
7. Receba a manifestação e as evidências pertinentes, permitindo resposta a novos elementos relevantes. Registre omissões ou recusas sem presumir culpa a partir delas.
8. Produza relatório motivado, distinguindo fatos comprovados, fatos controvertidos, disposições eventualmente ofendidas e conclusões propostas. A comissão não decide a destituição.
9. Durante o processo, preservem-se os registros, canais de comunicação e a integridade do Colégio Eleitoral. A instauração, isoladamente, não suspende o governo; atos específicos incompatíveis podem ser tratados pelo controle de conformidade, nos limites da seção 10.

### 9.3. Julgamento e consequências

10. Submeta a questão ao Colégio Eleitoral por votação secreta. Exija no mínimo três eleitores habilitados, quórum de dois terços e aprovação mediante **três quartos de todos os habilitados**, e não três quartos dos votos válidos dos presentes.
11. **Sem quórum, com irregularidade relevante ou com menos de três habilitados:** não declare destituição; corrija o vício ou aguarde condições legítimas para deliberar. Não reduza as exigências.
12. **Com votação regular e sem a maioria de três quartos:** declare rejeitada a destituição, registre o resultado e preserve o governo (ou a Regência por Impedimento independente, se existente). A reabertura sobre os mesmos fatos dependerá de novos elementos relevantes.
13. **Com a maioria de três quartos:** registre em ata a deliberação definitiva, formalize o Ato de Destituição Monárquica, comunique os membros e reconheça a vacância. A decisão não depende de assinatura, ratificação ou concordância do Monarca destituído.
14. Inicie a Regência Provisória. Qualquer designação sucessória do titular destituído fica ineficaz para a vacância resultante. Realize obrigatoriamente eleição extraordinária e a subsequente transição de acessos.
15. Não confunda a perda da função com expulsão automática da comunidade. Eventual sanção adicional dependerá de procedimento disciplinar independente, com defesa e proporcionalidade.

## 10. Controle de conformidade estatutária

**Fundamento:** arts. 19, 66–68 e 85–90.

Este mecanismo decide apenas se um ato contraria cláusula inviolável. Não é revisão política ordinária nem procedimento automático de destituição.

1. Identifique a disposição do ato questionado e a cláusula inviolável que ela contraria; fundamente especificamente a incompatibilidade.
2. O Conselho Administrativo delibera por dois terços de seus integrantes sobre a representação ao Monarca. Se o Conselho não tomar iniciativa, um terço do Colégio Eleitoral, não inferior a dois eleitores, poderá requerer diretamente a apreciação.
3. Registre a instauração válida, congele o eleitorado e dê ciência ao Monarca. Somente decisão de dois terços do Conselho pode suspender provisoriamente a disposição especificamente questionada; requerimento eleitoral sozinho não suspende o ato.
4. O Monarca poderá esclarecer, corrigir ou revogar a disposição incompatível, sem interferir na lista eleitoral ou nas garantias do procedimento. Se houver correção integral, registre a solução; não é necessária deliberação sobre matéria que não mais produza efeitos.
5. Persistindo a controvérsia, organize a instrução imparcial e votação de mérito secreta pelo Colégio Eleitoral, exigindo pelo menos três eleitores e votos favoráveis de dois terços de todos os habilitados.
6. **Se reconhecida a incompatibilidade:** registre a decisão, declare a ineficácia da disposição no que contraria as cláusulas invioláveis e preserve as demais disposições independentes. A decisão vincula os órgãos e não depende de veto, sanção ou ratificação do Monarca.
7. **Se não houver aprovação suficiente ou deliberação conclusiva:** não declare reconhecimento coletivo da incompatibilidade; eventual suspensão provisória não confirmada cessa ao término de trinta dias. Isso não convalida materialmente ato contrário a cláusula inviolável.
8. **Se os fatos apresentarem, além da incompatibilidade, fundamento grave para destituição:** poderá ser instaurado o procedimento próprio da seção 9, observados seus requisitos e maiorias. A declaração de incompatibilidade não destitui automaticamente o Monarca.

O controle poderá prosseguir mesmo depois de uma vacância, se o ato ainda produzir efeitos.

## 11. Continuidade e custódia digital

**Fundamento:** arts. 24–30, 51–54, 77–79 e 85.

### 11.1. Preparação durante o governo

1. Designar pelo menos dois Custódios distintos, além do Monarca, mediante Ato de Designação de Custódia, com aceitação expressa e registro.
2. Definir e manter um Plano de Continuidade Digital. Inventariar repositórios, organização, domínios, DNS, hospedagem, serviços de publicação, contas institucionais, responsáveis técnicos e métodos legítimos de recuperação.
3. Preferir estrutura organizacional institucional em lugar da dependência exclusiva de contas pessoais. No GitHub, a solução recomendada é uma organização proprietária dos repositórios, com o Monarca e os Custódios habilitados a administrá-la, conforme permitido pela plataforma.
4. Implementar autenticação multifator individual, permissões proporcionais e cópias de segurança recuperáveis, mantidas com guarda independente. Testar periodicamente a recuperação dos arquivos e a continuidade dos acessos.
5. Manter informações sensíveis em armazenamento seguro e restrito. O registro oficial pode indicar responsáveis, funções, datas e recursos, sem publicar senhas, chaves privadas, tokens, códigos de recuperação ou documentos pessoais.
6. Se algum recurso continuar associado a uma conta pessoal, verificar e preparar antecipadamente os mecanismos legítimos de transferência ou sucessão do fornecedor. O procedimento de sucessor pessoal do GitHub não substitui a propriedade organizacional, especialmente para repositórios privados.
7. Em mudanças de Custódios, transferir regularmente os acessos necessários antes de revogar acessos dispensáveis, preservar backups e registrar as alterações.

Documentação técnica: [continuidade da titularidade de organizações no GitHub](https://docs.github.com/en/organizations/managing-peoples-access-to-your-organization-with-roles/maintaining-ownership-continuity-for-your-organization), [transferência de repositórios](https://docs.github.com/en/repositories/creating-and-managing-repositories/transferring-a-repository), [sucessão de repositórios pessoais](https://docs.github.com/en/repositories/creating-and-managing-repositories/access-to-repositories) e [política para usuário falecido](https://docs.github.com/en/site-policy/other-site-policies/github-deceased-user-policy).

Os proprietários técnicos podem ter amplos poderes na plataforma; o plano não garante tecnicamente que alguém de má-fé deixe de interferir. Custódia compartilhada, registros verificáveis, autenticação própria e cópias independentes reduzem o risco.

### 11.2. Após vacância e durante a Regência

1. Verificar a ata de confirmação da vacância e identificar a Regência legítima. A mera notícia de falecimento ou indicação sucessória não autoriza a transferência de autoridade.
2. Preservar todos os repositórios, registros, serviços e acessos necessários, sem apagar histórico ou conteúdo.
3. Garantir acessos técnicos à Regência apenas no limite necessário à preservação e às atividades ordinárias; designações interinas de Custódios devem ser estritamente necessárias.
4. Se houver perda de acesso a recurso pessoal, utilizar o suporte e os mecanismos legítimos do fornecedor ou a cópia segura. Não se passar pelo falecido, não utilizar clandestinamente suas credenciais e não presumir que senhas ou titularidade legal sejam automaticamente transferidas pelo Estatuto.
5. Não conceder privilégios monárquicos definitivos a qualquer candidato ou sucessor ainda não investido.

### 11.3. Após a investidura

1. Verificar o ato de investidura e o registro da conclusão da Regência.
2. Conceder ao novo Monarca as permissões institucionais necessárias, com sua própria conta e autenticação.
3. Atualizar responsáveis, administradores e acessos dos serviços; revisar e revogar privilégios que deixaram de ser legítimos. Coordenar a rotação de credenciais institucionais quando necessária, sem acessar contas pessoais de antecessores.
4. Verificar acesso efetivo ao repositório, website, backups, domínio e serviços relacionados. Confirmar que a organização retém redundância administrativa suficiente e que o acervo e os registros permanecem íntegros.
5. Registrar a conclusão da transição, as pendências e os responsáveis, sem divulgar segredos ou dados pessoais.

A transição deverá ocorrer pelos meios legítimos de cada serviço. O apoio técnico não supõe transferência de propriedade jurídica nem autoriza atos que dependam de consentimento ou formalidade externa.

## 12. Formalização inicial e modelos de registro

**Fundamento:** arts. 17–18, 25–30, 79 e 91–95.

### 12.1. Entrada em vigor

1. Submeter o texto do Estatuto e deste Manual à apreciação institucional e registrar expressamente as respectivas aprovações. Não interpretar a simples existência dos arquivos no GitHub como aprovação.
2. Registrar a aprovação, sua data e o texto efetivamente aprovado.
3. Formalizar o primeiro Monarca, os órgãos institucionais, a lista inicial de eleitores, a aceitação dos Custódios e o Plano de Continuidade Digital.
4. Publicar a versão aprovada e seus atos iniciais no repositório oficial, com comunicação aos membros.
5. Atualizar o registro de atualizações e os meios institucionais de consulta. Alterações posteriores seguirão o rito estatutário.

### 12.2. Modelo recomendado para atos oficiais

```text
COLLEGIUM VERITATIS
[TIPO DE ATO] n.º [número/ano]
Autoridade ou órgão competente:
Data e hora:
Fundamentação estatutária:
Objeto:
Determinação ou declaração:
Data de eficácia:
Registro de autoria e aceitação, quando necessária:
```

Tipos de ato, conforme a hipótese: Decreto Régio; Ato de Designação Sucessória; Ato de Revogação Sucessória; Ato de Abdicação; Ato de Designação de Custódia; Ato de Nomeação; Ato de Reconhecimento de Impedimento Permanente; Ato de Destituição Monárquica; ata de confirmação de vacância, Regência ou investidura. Os últimos atos e atas são formalizados pelo órgão estatutariamente competente, não pelo Monarca quando ele próprio é objeto da decisão.

O Ato de Nomeação ordinária poderá consistir no próprio registro institucional, desde que contenha os elementos exigidos pelos arts. 12 e 18 do Estatuto. O modelo numerado acima é recomendado para atos autônomos e não exige a emissão de um Decreto Régio para cada nomeação.

### 12.3. Modelo recomendado para ata de deliberação

```text
Procedimento e referência estatutária:
Data de instauração e composição eficaz do eleitorado:
Comissão e verificação dos impedimentos:
Objeto e fundamento da deliberação:
Garantias observadas:
Eleitores habilitados:
Participantes:
Votos válidos / brancos / nulos:
Resultado agregado (por candidato ou opção):
Quórum de participação exigido:
Maioria exigida:
Decisão e fundamentação:
Efeitos e providências seguintes:
Local de registro:
```

Não incluir escolhas individuais, credenciais, documentos pessoais, dados clínicos ou informações privadas desnecessárias na ata pública. A documentação estritamente necessária à instrução deverá ser preservada em acesso restrito.

### 12.4. Admissão, disciplina e atividade editorial

O Estatuto estabelece os órgãos competentes, os direitos dos membros e os limites fundamentais. Os passos detalhados de admissão, advertências, validade das sanções, recursos e revisão editorial serão especificados no Regimento Interno e nas Diretrizes Editoriais próprios, sem criação de novas sanções ou requisitos de participação por este Manual.
