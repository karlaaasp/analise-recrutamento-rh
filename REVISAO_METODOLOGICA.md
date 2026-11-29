# Revisão metodológica — Análise de Recrutamento (RH)

## Escopo
Esta revisão foi preparada em uma cópia do notebook original. O arquivo 01_analise_exploratoria.ipynb permanece intacto na branch main.

## Achados prioritários

1. **Granularidade e chaves:** a tabela de processos contém IDs de candidatos repetidos, mas não apresenta id_vaga ou id_candidatura. Remover duplicatas mantendo o primeiro registro pode apagar candidaturas ou etapas legítimas. É necessário confirmar a unidade de observação e a chave primária com a origem dos dados.
2. **Funil:** contagens por etapa atual não equivalem necessariamente a um funil de passagem. Para calcular conversão entre etapas, o ideal é ter histórico de eventos com data, candidatura e etapa.
3. **Idade:** o comentário original menciona menores de 18, mas o código substituía valores abaixo de 16. A versão revisada sinaliza valores fora do intervalo definido e evita imputação automática.
4. **Salário:** substituir 80.000 por 5.300 sem regra documentada pode introduzir viés. O valor deve ser validado na fonte; se não for possível, sinalizar e fazer análise de sensibilidade.
5. **Diversidade:** taxas descritivas não permitem concluir ausência ou presença de discriminação. É preciso considerar amostras, composição das vagas e diferenças por etapa.
6. **Tempo de contratação:** média de 24 dias deve vir acompanhada de mediana, quartis e tamanho da amostra. Benchmark externo exige fonte verificável e comparação equivalente.
7. **Geografia e turnover:** não é possível inferir maior rotatividade a partir da cidade de origem dos candidatos sem dados de empregados e desligamentos.

## Alterações feitas na cópia
- Troca do caminho fixo do Google Drive por upload dos três CSVs no Colab.
- Remoção da deduplicação automática de processos por candidato; agora a cópia exibe os registros repetidos para investigação.
- Ajuste da regra de idade para sinalizar valores abaixo de 18 ou acima de 70, sem substituí-los automaticamente.
- Revisão das conclusões para distinguir observação, hipótese e recomendação.
- Limpeza das saídas antigas do notebook para evitar que resultados desatualizados sejam confundidos com uma execução nova.

## Pendências antes de validar os resultados
- Disponibilizar candidatos.csv, vagas.csv e processo_seletivo.csv para reexecução.
- Confirmar a granularidade de cada tabela e resolver IDs repetidos com critério documentado.
- Revisar as junções e adicionar validações de cardinalidade (validate=) nos merge.
- Calcular denominadores, volumes e intervalos de incerteza para taxas com amostras pequenas.
- Recalcular todas as métricas e gráficos após a resolução da granularidade.

**Importante:** esta revisão não reexecutou a análise porque os CSVs não estão no repositório. Portanto, os números do notebook original ainda precisam ser recalculados e validados.
