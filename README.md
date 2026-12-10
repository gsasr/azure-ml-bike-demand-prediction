# Previsão de demanda de bicicletas com Azure Machine Learning

Projeto da formação Microsoft Azure AI-900 Fundamentals da DIO. O objetivo é estimar o total diário de aluguéis de bicicletas com dados de calendário e clima.

## Dados e método

O conjunto público da Capital Bikeshare, preparado para o laboratório da Microsoft, contém 731 registros diários. O Azure ML Studio validou o arquivo MLTable e registrou o ativo bike-rentals, versão 1. A coluna rentals é o alvo da regressão. [Laboratório de referência](https://microsoftlearning.github.io/AI-900-AIFundamentals/instructions/02-module-02.html)

## Reprodução no Azure ML Studio

1. Crie um workspace em um grupo de recursos dedicado. O projeto usou ml-bike-demand-dio no grupo rg-dio-bike-demand, em East US 2.
2. Em Automated ML, crie um job de regressão. Registre a tabela com From a URI e informe a pasta pública https://raw.githubusercontent.com/MicrosoftLearning/mslearn-ai-fundamentals/main/data/ml/bike-data. Mantenha a validação ativada.
3. Defina rentals como alvo, Random Forest e LightGBM como candidatos e erro quadrático médio normalizado (NRMSE) como métrica principal. Reserve 10% para validação.
4. Use CPU serverless Standard_DS2_v2 com uma instância. Limite o experimento a 15 minutos, três tentativas, uma tentativa por vez e um nó.
5. Em Best model summary e Models + child jobs, compare o NRMSE das tentativas concluídas. Valores menores indicam menor erro na validação.
6. Nesta interface, o fluxo de publicação fica em Deploy → Real-time endpoint. Escolha autenticação e uma instância compatível, execute a inferência na aba Test e guarde o resultado antes de remover o endpoint de demonstração.

## Situação do experimento

O dataset foi registrado e o treinamento dio-bike-automl foi enviado ao Azure. A avaliação e o teste do endpoint estão em andamento.
