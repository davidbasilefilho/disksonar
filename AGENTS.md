# disksonar

Aplicativo Windows em Rust; os scripts de build e release em `scripts/` rodam com Bun. O [README](README.md) apresenta o aplicativo. As regras de pontuação estão em [docs/diagnostico.md](docs/diagnostico.md), e as releases em [docs/releases.md](docs/releases.md).

## Onde fica cada coisa

- `crates/disksonar-core`: modelo, leitura dos setores SMART, nota e histórico. Não depende do Windows.
- `crates/disksonar-windows`: descoberta e consulta dos discos.
- `src/`: coleta, textos (`present.rs`), janela (`ui.rs`) e exportação.

## Antes do push

Rode só as verificações do que mudou; a CI executa a validação completa em Windows x64 e ARM64.

- Rust: `mise run fmt` e os testes do crate alterado, por exemplo `mise exec -- cargo test -p disksonar-core`.
- Scripts: `mise run release-check`.
- Código só de Windows, a partir do Linux: `cargo check --workspace --all-targets --all-features --target x86_64-pc-windows-gnu`, depois de `rustup target add x86_64-pc-windows-gnu`. Isso confere os tipos, mas não executa os testes de Windows.

## Cuidados

- Use as constantes do `windows-sys` para códigos e propriedades do Windows. Um número copiado à mão errado só aparece como leitura ausente.
- Todo texto da janela passa por `locale::tr`, com a versão em português e em inglês.
- Atributos ATA brutos não têm unidade confirmada: mostre o valor, sem interpretá-lo. A única exceção é o aviso de muitos setores com defeito em disco rígido (`health.rs`).
- `channel-install` e o publicador só aceitam execuções cujo `.github/workflows/validation.yml` é igual ao de `main`. Ao mudar esse arquivo em `dev`, as pré-releases param até a mudança chegar a `main`.

## Branches

Abra o branch a partir de `dev`, com o nome `release/<versão>/<tipo>/<mudança>` (por exemplo `release/0.1.0/fix/historico`), e o PR para `dev`. Só `dev` vai para `main`. O título do PR vira o commit, no formato `fix: corrige a leitura`, e o check `pull-request` confere o título e as branches.
