# PagSys · Gestão de preços e notificações

Aplicação demonstrativa em **Django** para gerenciar clientes, produtos e condições de pagamento. A integração com a **Twilio** automatiza o aviso de redução de preço por SMS.

## Exemplo fictício de uso

Uma cliente comprou um produto por R$ 120. Quando o preço cai para R$ 100, o sistema identifica a compra anterior e envia um aviso à cliente. A equipe comercial também pode gerar um relatório em PDF com os preços associados a cada cliente.

## Estado do projeto

Aplicação demonstrativa. Utilize dados fictícios e credenciais de teste. O envio de SMS pode gerar custos. A execução e a segurança para produção não foram validadas nesta revisão.

## Funcionalidades

- Cadastro de **clientes**, **produtos**, **preços** e **condições de pagamento**.
- Atualização de preços de produtos com **notificação automática** via SMS.
- Integração com a API do Twilio para envio de mensagens.
- Geração de relatórios em PDF com detalhes dos clientes e preços associados.

---

## Tecnologias Utilizadas

- **Python 3.12**
- **Django 5.1.5**
- **Django REST Framework**
- **xhtml2pdf** para geração de PDFs
- **Twilio API** para envio de SMS
- **PostgreSQL** (ou outro banco de dados suportado pelo Django)
- **python-dotenv** para gerenciamento de credenciais

---

## Como avaliar a demonstração

Em ambiente de teste, cadastre um produto e associe uma compra fictícia a um cliente. Compare o comportamento ao manter, aumentar e reduzir o preço. Apenas a redução deve gerar um aviso. Use um simulador de SMS para evitar envios reais e confira o relatório em PDF.

## Contribuições

Contribuições são bem-vindas! Siga os passos abaixo para colaborar:

1. Faça um fork do repositório.
2. Crie uma branch com sua feature/bugfix:
   ```bash
   git checkout -b minha-branch
   ```
3. Commit suas alterações:
   ```bash
   git commit -m "Minha contribuição"
   ```
4. Faça um push para sua branch:
   ```bash
   git push origin minha-branch
   ```
5. Abra um Pull Request no repositório original.

---

## Licença

Este projeto está licenciado sob a [MIT License](LICENSE).

---

## Contato

[Perfil no GitHub](https://github.com/MatrixRM)
