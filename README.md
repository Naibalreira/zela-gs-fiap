<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/zela-logo-escuro.png">
    <img src="assets/zela-logo-claro.png" alt="Logo da Zela" width="260">
  </picture>
</p>

<h3 align="center">A pulseira que observa quem espera no pronto-socorro</h3>

<p align="center">
  Global Solution 2026.2 · FIAP · Tecnologia em Inteligência Artificial · desafio CitizenTech
</p>

---

## Sobre o projeto

A **Zela** é um protótipo acadêmico de pulseira com **ESP32** para pacientes que já passaram pela triagem e aguardam atendimento no pronto-socorro. A pulseira mede **frequência cardíaca**, **saturação de oxigênio (SpO₂)** e **temperatura**, classifica cada leitura em **NORMAL**, **ATENÇÃO** ou **CRÍTICO** e avisa a equipe de enfermagem.

Este repositório reúne o **banco de dados** (Cognitive Data Science) e a **segurança dos dados** (Cognitive Cyber Security) da Zela.

> ⚠️ Projeto acadêmico. A Zela não é um dispositivo médico: os limites são de demonstração, sem valor clínico, e todas as medições são **simuladas**.

## 🗄️ Banco de dados (MySQL)

Modelagem conceitual e lógica no **brModelo** e implementação física em **MySQL**, com 7 tabelas: `Unidade`, `TipoMedicao`, `Pulseira`, `Sensor`, `Monitoramento`, `Medicao` e `Alerta`.

| Modelo conceitual | Modelo lógico |
| --- | --- |
| ![Modelo conceitual](banco-de-dados/modelo_conceitual.png) | ![Modelo lógico](banco-de-dados/modelo_logico.png) |

**Destaques**
- **Integridade no próprio banco:** chaves estrangeiras, `CHECK` de status e de origem do dado, `UNIQUE` para impedir leitura ou alerta duplicado.
- **Limites configuráveis:** os limites de atenção e crítico de cada sinal ficam na tabela `TipoMedicao`, e não no código.
- **Trigger `trg_alerta_medicao`:** a cada medição inserida, o banco compara o valor com os limites e grava o alerta automaticamente, sem repetir alerta do mesmo nível no mesmo monitoramento. Se o paciente piora de ATENÇÃO para CRÍTICO, um novo alerta é gerado.
- **Function** `fn_valor_minimo_sensor` e **procedure** `sp_relatorio_unidade` (relatório por unidade).
- **Normalização** até a 3FN, com a tabela `Alerta` desnormalizada de propósito, como registro de auditoria.
- **LGPD:** nenhum nome ou documento é guardado; o paciente é identificado por um código (`PAC-0001`).

| Sinal | Atenção | Crítico |
| --- | --- | --- |
| Frequência cardíaca (bpm) | ≥ 110 ou < 50 | ≥ 130 |
| SpO₂ (%) | < 95 | < 90 |
| Temperatura (°C) | ≥ 37,8 | ≥ 39,0 |

## 🔐 Cyber Security (Python)

O programa `seguranca.py` aplica três proteções ao fluxo de dados da pulseira:

1. **Validação de entrada:** recusa texto e valores impossíveis (FC de 20 a 250, SpO₂ de 50 a 100, temperatura de 30 a 45 °C).
2. **Integridade com hash SHA-256:** gera a "impressão digital" do CSV e bloqueia o processamento se o arquivo for alterado depois de gerado.
3. **Pseudonimização (LGPD):** a saída mostra só o código do paciente, nunca nome ou CPF.

O arquivo `testes_seguranca.py` roda três testes (entrada inválida, arquivo adulterado e dados pessoais). O resultado está em [`saida_testes.txt`](cyber-security/saida_testes.txt).

## ▶️ Como executar

**Banco de dados:** abra `banco-de-dados/Zela_BancoDeDados.sql` no MySQL Workbench e execute o script inteiro. Ele cria o banco `zela`, as tabelas, a trigger, a function e a procedure, e carrega os dados de exemplo.

**Cyber Security** (Python 3, sem bibliotecas externas):

```bash
cd cyber-security
python testes_seguranca.py
```

## 📁 Estrutura

```
banco-de-dados/
  Zela_BancoDeDados.sql      script completo (DDL, trigger, function, procedure, dados e consultas)
  Zela_Conceitual.xml        modelo conceitual (brModelo)
  Zela_Logico.xml            modelo lógico (brModelo)
  modelo_*.png               prints dos modelos
cyber-security/
  seguranca.py               as três proteções
  testes_seguranca.py        testes
  medicoes_pulseira_simuladas.csv
  saida_testes.txt
```

## 🛠️ Tecnologias

MySQL · SQL (DDL, DML, trigger, function, procedure) · brModelo · Python · SHA-256 (`hashlib`) · LGPD

---

Dados simulados com faixas inspiradas no dataset público do Zenodo *Five vital signs of normal people*.

Portfólio de **Naiara Sousa Soares** · [LinkedIn](https://www.linkedin.com/in/naiara-soares-60a165330)
