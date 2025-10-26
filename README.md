🚗 Locadora GUI (Tkinter)

App simples em Python + Tkinter para gerenciar carros, clientes e locações com relatórios rápidos — tudo em memória (sem banco de dados).

🧩 Funcionalidades

Carros: cadastro com modelo, placa (única), cor e diária (R$)

Clientes: cadastro com nome, CPF (único) e celular

Locações: agendar locação (remove o carro da lista de disponíveis), cálculo automático de dias e valor total

Devolução: fecha locação, define forma de pagamento (Dinheiro/Pix/Cartão) e calcula troco (se Dinheiro)

Relatórios: contagem de abertas/fechadas, faturamento realizado, faturamento previsto e total estimado

Validações úteis: formato de data (AAAA-MM-DD), CPF/placa duplicados, datas inconsistentes, etc.

🖥️ Como usar

Tenha Python 3 instalado (Tkinter já vem no Python completo).

Salve o arquivo como locadora_tk.py.

Rode:

python locadora_tk.py


Use as abas:

Carros: cadastre veículos (placa não pode repetir)

Clientes: cadastre clientes (CPF não pode repetir)

Locações: selecione CPF, placa, início e fim previsto → Agendar

Receber devolução: selecione a locação ABERTA, informe data fim real e pagamento, confirme

Relatórios: clique em Atualizar quando quiser

Dica: as datas devem ser no formato AAAA-MM-DD (ex.: 2025-10-26). O app mantém tudo em memória; ao fechar, os dados se perdem.

🧠 Tecnologias

Python 3

Tkinter / ttk

datetime (cálculo de dias)

📄 Licença

Uso livre para fins pessoais e educacionais.
