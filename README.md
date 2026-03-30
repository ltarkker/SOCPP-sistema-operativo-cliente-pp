# 🖥️ SOCPP — Sistema Operativo Cliente — Plataforma Proprietária

| Campo | Informação |
|---|---|
| **Curso** | CTeSP em Redes e Sistemas Informáticos |
| **Instituição** | ISTEC Porto |
| **Ano Letivo** | 2023/2024 |
| **Semestre** | 2.º Semestre |
| **Unidade Curricular** | Sistema Operativo Cliente — Plataforma Proprietária |
| **Docente** | Prof. Tiago Teixeira |
| **Estudante** | Gonçalo Lopes Fernandes |
| **Número de Aluno** | 2022148 |
| **Nota Final** | ⏳ Pendente (publicação prevista: junho 2026) |

---

## 📖 Sobre esta UC

Unidade curricular focada na administração e resolução de problemas em sistemas operativos cliente Windows. Foram abordados o processo de arranque do Windows (BIOS, POST, MBR, NTLDR, kernel), modo de segurança, diferenças entre arquiteturas 32/64 bits, gestão de contas de utilizador (local vs. domínio/Active Directory), diagnóstico de BSOD, resolução de problemas de rede (DNS, IP), particionamento de disco, instalação de software e language packs via linha de comandos, e administração com Windows Server.

---

## 📁 Estrutura do Repositório

```
SOCPP-sistema-operativo-cliente-pp/
├── exercicios/                                           # Trabalhos práticos e capturas (7 itens)
│   ├── 1ª Print.png                                      # Screenshot CMD — instalação de software via CLI
│   ├── 2ª Print.png                                      # Screenshot CMD + Cekli PhotoLab 0.4.0 aberto
│   ├── 1ª imagem.png                                     # Comando: Lpksetup.exe /i language_list
│   ├── 2ª imagem.png                                     # Comando: Lpksetup.exe /i language_list /p language_pack_path
│   ├── 1ª tentativa.png                                  # Erro lpksetup /i .cab — argumento inválido
│   ├── Trabalho de investigação - 20 valores.pdf         # Trabalho de investigação — 7 questões sobre Windows (20 valores)
│   └── Projeto SOC PP - Gonçalo Fernandes.pdf            # Projeto — Instalação de language packs via lpksetup
├── material/                                             # Material de apoio (4 itens)
│   ├── cekliphotolab.exe                                 # Aplicação Cekli PhotoLab 0.4.0 — exercício de instalação via CLI
│   ├── Exercício Prático.txt                             # Enunciado: instalar pack de linguagem por linha de comandos
│   ├── guia DC.pdf                                       # Guia de Domain Controller
│   └── Windows server guias.pdf                          # Guia de Windows Server
├── notas/                                                # Notas e avaliação
│   └── a.txt                                             # Placeholder
└── README.md
```

---

## ✅ Trabalhos Realizados

### Trabalho de Investigação — 20 Valores
**Aluno:** Gonçalo Fernandes · Nº 148 | **Data:** 16/04/2024

Trabalho de investigação com 7 questões teóricas sobre administração Windows:

| # | Questão | Cotação | Temas |
|---|---|---|---|
| 1 | Processo de inicialização do Windows | 3 val. | BIOS, CMOS, POST, MBR, NTLDR, Boot Loader, kernel, DLLs, drivers |
| 2 | Modo de segurança no arranque | 3 val. | Ativação, cenários de utilização, desinstalação de drivers problemáticos |
| 3 | Diferenças entre 32 bits e 64 bits | 3 val. | Capacidade de processamento, velocidade, segurança, multicore |
| 4 | Conta local vs. conta de domínio | 3 val. | Utilizador local (PC), Active Directory, controlador de domínio |
| 5 | Diagnóstico de BSOD (Blue Screen) | 2 val. | Causas (70% drivers, 10% hardware), passos de diagnóstico, verificador de segurança |
| 6 | Problemas de conectividade de rede | 3 val. | DNS (configuração manual), IP (`ipconfig /release`, `ipconfig /renew`) |
| 7 | Particionamento de disco | 3 val. | Unidade única vs. múltiplas partições, SSD vs. HDD, fragmentação |

---

### Projeto SOC PP — Instalação de Language Packs via CLI
**Aluno:** Gonçalo Fernandes · Nº 2022148 | **Data:** 22/04/2024

Projeto prático de instalação de pacotes de linguagem (language packs) no Windows via linha de comandos com `lpksetup.exe`:

| Exemplo | Comando | Descrição |
|---|---|---|
| 1.º | `lpksetup /i .cab` | Tentativa inicial — erro de argumento inválido |
| 2.º | `Lpksetup.exe /i language_list` | Instalação com lista de idiomas (`/i` instala, `/u` desinstala) |
| 3.º | `Lpksetup.exe /i language_list /p language_pack_path` | Instalação com diretório do pacote (`/p` designa caminho) |

---

### Exercício Prático — Instalação de Software via CLI
**Data:** 19/04/2024

Instalação da aplicação **Cekli PhotoLab 0.4.0** via `cmd.exe`:
- Navegação com `cd Desktop`
- Tentativas com diferentes nomes de executável até acertar `cekliphotolab.exe`
- Verificação com `time /t` e `date /t`

---

## 🧠 Temas Abordados na UC

| Tema | Conteúdo |
|---|---|
| Arranque do Windows | BIOS, CMOS, POST, MBR, Boot Loader (NTLDR), kernel |
| Modo de Segurança | Ativação, diagnóstico, desativação de componentes |
| Arquitetura 32/64 bits | Diferenças de processamento, memória, segurança |
| Contas de Utilizador | Local vs. Domínio, Active Directory, permissões |
| BSOD | Causas, logs de eventos, diagnóstico, drivers |
| Rede | DNS, configuração IP, `ipconfig`, resolução de problemas |
| Particionamento | Unidade única vs. múltiplas partições, SSD vs. HDD |
| Linha de Comandos | `cmd.exe`, instalação de software, `lpksetup.exe` |
| Language Packs | Instalação/desinstalação via CLI (`/i`, `/u`, `/p`) |
| Windows Server | Guias de configuração, Domain Controller |

---

## 📬 Contacto

**Gonçalo Fernandes** · [goncalo.fernandes.2022148@my.istec.pt](mailto:goncalo.fernandes.2022148@my.istec.pt)

---

*CTeSP em Redes e Sistemas Informáticos · ISTEC Porto · 2023/2024*
