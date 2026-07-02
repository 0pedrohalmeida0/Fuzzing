Fuzzing Auditor & Stress Tester (Python)
[PT-BR]
Esta ferramenta foi desenvolvida para realizar auditorias de segurança em APIs e endpoints, focando em testes de fuzzing (envio de entradas maliciosas/inesperadas) e testes de estresse de carga. O software automatiza a verificação da robustez do servidor e a capacidade de filtragem de dados de entrada, auxiliando na identificação de falhas de lógica de negócio e validação de segurança.

[EN-US]
This tool was developed to perform security audits on APIs and endpoints, focusing on fuzzing (sending malicious/unexpected inputs) and stress testing. The software automates the verification of server robustness and data filtering capabilities, aiding in the identification of business logic flaws and security validation.

🚀 Funcionalidades / Features
Payload Injection: Testes automatizados com cargas úteis de SQL Injection, XSS e estouro de buffer.

Furtividade Ajustável: Configuração de pausas (time.sleep) para evitar bloqueios automáticos por Firewalls (WAF).

Stress Test: Execução multithreaded para avaliar a resiliência do servidor sob alta carga de requisições.

Header Spoofing: Suporte a cabeçalhos customizados (User-Agent) para simular tráfego legítimo de navegadores.

🛠️ Como utilizar / How to use

Configuração:
Edite o arquivo fuzzer.py e insira suas credenciais de autenticação (apikey e Bearer Token) extraídas do painel Network do seu navegador.

Execução:

Bash
python batata.py

⚠️ Aviso de Segurança / Security Notice

[PT-BR]
Esta ferramenta é estritamente educacional e deve ser utilizada apenas em sistemas de sua propriedade ou para os quais você possui autorização expressa de teste. O uso deste software em ambientes de terceiros sem permissão é ilegal.

[EN-US]
This tool is for educational purposes only and must be used strictly on systems you own or have explicit authorization to test. Using this software on third-party systems without permission is illegal.

🧠 Metodologia de Teste / Testing Methodology
A ferramenta opera validando como o servidor processa diferentes tipos de entrada, desde dados normais até sequências de caracteres maliciosas.
