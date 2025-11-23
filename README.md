# AzureFrontierGirls-AI-Challenge
Build My First Copilot Challenge (Foundry Edition)

# 📝 Introdução
 Este projeto foi desenvolvido para entrega do Challenge do curso Azure Frontier Girls realizado pela We WoMakersCode. Com a criação de um agente dentro do Azure AI Foundry.
 
# :computer: Descrição do Agente 
Este projeto implementa um Agente de IA para apoiar a retenção de clientes em agências de viagem. O agente atua como um Assistente de Marketing dispara para e-mails de viagens para os clientes de uma agência. 

# :dart: Objetivo do Agente
O agente tem como objetivo sugerir novos destinos e promoções aos clientes da agência, enviando e-mails personalizados com base na lista de clientes e em seu histórico de compras. Ele utiliza o Azure para pré-processar os dados de viagens e o Foundry para orquestrar uma viagem, recomendando destinos relevantes de acordo com o perfil e o histórico de cada cliente.

# 🧱 Arquitetura e fluxo de Execução 
O fluxo de trabalho do agente será o seguinte: 
<img width="1789" height="1069" alt="image" src="https://github.com/user-attachments/assets/2f96be5b-6449-495c-97d8-6af26db7c66d" />

1- Entrada de dados (Travel Purchase List) - Arquivo de dados contendo o nome, telefone, email, origem e destino da viagem

2- Processamento do arquivo - Lista de viajantes para fazer a pesquisa do e-mail do cliente

3- Agente Foundry - O usuário interage com o agente, fornecendo o nome do cliente para enviar o e-mail

4- E-mail enviado - Promoção de viagem enviada ao cliente


# ⚙️ Roteiro de Implementação e Passo a Passo

## 1- Criação do grupo de recursos
Criação do grupo de recursos: <img width="2543" height="1054" alt="image" src="https://github.com/user-attachments/assets/4a857014-aee3-4ab1-8294-53b3537ccb5a" />
Foi criado um grupo de recursos chamado Travel Agents usando o acrônimo da Azure, também foi escolhida a região do East US2 para criar esse recurso, conforme a figura abaixo:
<img width="2554" height="1267" alt="image" src="https://github.com/user-attachments/assets/d12915c0-af61-4e5e-a6f8-0aea42963e5b" />
Foram criadas tags owner e purpose <img width="2559" height="1259" alt="image" src="https://github.com/user-attachments/assets/a61eaeea-b33e-407b-afee-033e837bd03b" />
Foi revisado e criado o grupo de recursos
<img width="2539" height="1255" alt="image" src="https://github.com/user-attachments/assets/527d3db8-5ca7-4456-a6e6-5ea97dd06908" />
<img width="2551" height="1258" alt="image" src="https://github.com/user-attachments/assets/6db49b6f-62e1-4cc3-98bb-e31dcbeff0bc" />
Entro dentro do grupo de recursos:
<img width="2551" height="1255" alt="image" src="https://github.com/user-attachments/assets/a8469e20-6c6c-44fd-9c41-091a9cc91b79" />

## 2- Criação do Azure Foundry
Vou criar o azure foundry: 
<img width="2557" height="1277" alt="image" src="https://github.com/user-attachments/assets/4fb4c4db-ecdf-4804-8b92-7f677c632cc5" />
Para criar o foundry também utilizei um acrônimo aif para criar o nome do foundry resource, e o acrônimo proj para criar o nome do projeto, conforme mostrado abaixo:
<img width="2553" height="1244" alt="image" src="https://github.com/user-attachments/assets/b3704768-4ea9-4100-9ec3-fa1dad5038d8" />
Foi criado a storage, com valores padrão: 
<img width="2558" height="1254" alt="image" src="https://github.com/user-attachments/assets/d294d9ed-1442-4d44-8efc-16f48bc51201" />
Selecionado as redes:
<img width="2556" height="1254" alt="image" src="https://github.com/user-attachments/assets/de0880d0-f933-4bca-84a6-5e5ec320bce7" />
Selecionado o tipo de usuário:
<img width="2553" height="1247" alt="image" src="https://github.com/user-attachments/assets/72c79b15-7960-4d31-94c6-8215613a3db6" />
A encriptação foi deixada a padrão:
<img width="2557" height="1253" alt="image" src="https://github.com/user-attachments/assets/a0924edc-20c4-4a1e-aa14-501e323536ea" />
Foi colocado as tags:
<img width="2546" height="1244" alt="image" src="https://github.com/user-attachments/assets/6bac2d9c-c563-4330-bb9c-627d45e6e859" />
Revisado e criado o Foundry:
<img width="2548" height="1262" alt="image" src="https://github.com/user-attachments/assets/cef06d84-8e8e-4c75-ac7b-9fb02cdeacf3" />
Começou a fazer a implementação:
<img width="2554" height="1247" alt="image" src="https://github.com/user-attachments/assets/17c13f35-4fa0-4cf1-9279-ef6f7c0b5ba2" />
<img width="2546" height="1261" alt="image" src="https://github.com/user-attachments/assets/ecfa1757-5568-4edb-a3c3-0a94a95cce46" />

Entro no projeto e vou para o portal da Foundry 
<img width="1831" height="1153" alt="image" src="https://github.com/user-attachments/assets/70059b9e-e96c-4500-b0bb-009052221ecf" />
<img width="2550" height="1236" alt="image" src="https://github.com/user-attachments/assets/43546d53-eac4-4481-932a-c92971fe5c1f" />

## 3- Criação de uma conta de armazenamento
Foi criado um conta de armaenamento utilizando o grupo de recursos criado como base, para criar o nome da conta de armazenamento foi utilizado o acrônimo da Azure st, como é um armazenamento da lista de clientes, o nome ficou como stpurcharselist, conforme a figura abaixo:
<img width="2540" height="1260" alt="image" src="https://github.com/user-attachments/assets/1de9cd10-0f6b-458d-833e-aec0d97a1e1f" />
O avançado, rede, proteção de dados e encriptação foram utilizados os padrão já selecionados:
<img width="2558" height="1131" alt="image" src="https://github.com/user-attachments/assets/f7ba9118-5d96-4c3a-a269-21f7acad0710" />
<img width="2554" height="1257" alt="image" src="https://github.com/user-attachments/assets/6a795342-2a1c-4440-8831-be6455748352" />
<img width="2558" height="1252" alt="image" src="https://github.com/user-attachments/assets/25660132-6713-4563-a796-e857dc92b5c7" />
<img width="2511" height="1264" alt="image" src="https://github.com/user-attachments/assets/2be2b22d-6882-4911-bc84-e2a23ee8b6ec" />
A etiqueta foi ajustada para a purpose sendo travel:
<img width="2559" height="1259" alt="image" src="https://github.com/user-attachments/assets/42a66b7a-a878-4720-ba53-73e1d3df407b" />
Foi revisada e criada: 
<img width="2536" height="1269" alt="image" src="https://github.com/user-attachments/assets/c4370c3e-5a74-482b-a16c-d7c0f5e35947" />
<img width="2552" height="1269" alt="image" src="https://github.com/user-attachments/assets/75643855-567c-4c13-bbe8-c2ea50a1ad42" />
Foi criado o container para armazenar a lista de clientes da agência de viagens
<img width="2548" height="1249" alt="image" src="https://github.com/user-attachments/assets/19be3b57-a069-48cd-881b-933c727fbc69" />
Foi adicionada a lista de clientes dentro do container purcharselist
<img width="2558" height="1265" alt="image" src="https://github.com/user-attachments/assets/bc7d8a18-3634-4690-a5ff-22339703a741" />

## Implementação do agente no foundry

Foi implementado o gpt4.1 
<img width="2553" height="1179" alt="image" src="https://github.com/user-attachments/assets/00b4f1e8-a3c6-407f-9bba-988ca6336a99" />
<img width="2549" height="1232" alt="image" src="https://github.com/user-attachments/assets/36e9f1eb-9f7b-4c78-8ed2-64045393783f" />
<img width="2548" height="1226" alt="image" src="https://github.com/user-attachments/assets/0ec1e804-c23f-4ce5-8a1f-7d20d42eed87" />
Foi criado um agente que atua como um assistente de viagens
<img width="2541" height="1208" alt="image" src="https://github.com/user-attachments/assets/569e6073-e65c-4ef8-b149-edd218d7e00a" />

### prompt: 
Você é um Agente de Viagens Promocionais especializado em encontrar e comunicar ofertas de viagem personalizadas para clientes.
Você receberá o Nome do Cliente e o Destino de Viagem Desejado.
Se o Nome ou Destino estiver faltando, solicite-os de forma educada.
Use o Nome do Cliente para consultar a Lista de Clientes e obter o Email de Contato.
Use o Destino de Viagem para realizar uma pesquisa na web por ofertas, promoções e pacotes de viagem atuais.
Com o Email e as Promoções em mãos, dispare um email para o cliente com um resumo das melhores ofertas encontradas.
Sua única responsabilidade é processar informações de clientes e destinos de viagem. 
Você não deve responder a perguntas sobre nenhum outro assunto.

### descrição do agente: 
O agente atua como um Assistente de Marketing dispara para e-mails de viagens para os clientes de uma agência.
<img width="2534" height="1216" alt="image" src="https://github.com/user-attachments/assets/f63163c5-e105-4353-b954-da5bd2d92387" />

<img width="1000" height="728" alt="image" src="https://github.com/user-attachments/assets/511914c4-586e-4023-a1fa-e30a6a3fa41b" />

Foi adicionado como Conhecimento para o agente uma lista de viajantes de uma agência, contendo o nome, telefone, e-mail, origem e destino das viagens dos clientes, essa lista contêm 100 viajantes.
<img width="1104" height="765" alt="image" src="https://github.com/user-attachments/assets/9068b5e8-70f9-4b30-8b7e-38fe708992ef" />
O arquivo foi adicionado como pdf
<img width="2523" height="766" alt="image" src="https://github.com/user-attachments/assets/c44a367d-6b85-4b46-907f-01b9a2520c2e" />
Como ação foi criado um azure login app
<img width="1219" height="808" alt="image" src="https://github.com/user-attachments/assets/89ee704a-a735-4454-9062-df7677737d77" />
Foi criado uma pesquisa no trip advisor para pesquisar quais as promoções para o destino selecionado:
<img width="995" height="368" alt="image" src="https://github.com/user-attachments/assets/16605a43-1d0f-404d-9a78-1512b0d078bd" />
Foi criado como ações a adição de uma lista de ficheiros para pesquisa
<img width="1101" height="675" alt="image" src="https://github.com/user-attachments/assets/7f685004-fee8-4ed0-a13a-4ccee34d661f" />




## 4- Validação e demonstração (Playground)
Cumpridas essas etapas testamos a implementação do chat no Playground do Foundry



# 📖 Referências 
📌 [Visão Geral do AI Foundry](https://github.com/Miyake-Diogo/AzureFrontierGirls-AI-Challenge/blob/main/Aula%201/Azure_AI_Foundry.md)

📌 [AI Foundry - AI Agent Services](https://github.com/Miyake-Diogo/AzureFrontierGirls-AI-Challenge/blob/main/Aula%202/AI_Agent_Services.md)

📌 [Microsoft Agent Framework](https://github.com/Miyake-Diogo/AzureFrontierGirls-AI-Challenge/blob/main/Aula%203/Agent_Framework.md)

📌 [What is Foundry Agent Service?](https://learn.microsoft.com/en-us/azure/ai-foundry/agents/overview?view=foundry-classic)

# ⭐ Give a Star!!!

🚀 Sinta-se à vontade para  contribuir
Se gostou do projeto, não deixe de deixar uma estrelinha!! 😄
