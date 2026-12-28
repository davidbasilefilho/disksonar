# Diagnóstico do disksonar

A indicação de saúde combina o veredito do dispositivo com evidências disponíveis, como desgaste, reserva e alertas NVMe. O percentual em destaque, quando aparece, indica resistência nominal restante. Ele não é uma probabilidade de falha. Desgaste informado de zero é uma medição válida. Valores ausentes aparecem como indisponíveis.

A nota de 0 a 100 define o estado e aparece na exportação. Nota até 50 ou qualquer aviso leva a **Atenção**, e uma falha relatada pelo próprio dispositivo leva a **Crítico**. Uma leitura sem fonte de desgaste é **Limitada**, e sem evidência utilizável o estado é **Indisponível**.

Para NVMe, a fonte preferencial é Percentage Used. Quando faltam informações, a leitura também consulta os contadores de confiabilidade do Windows para o mesmo caminho de disco. Os dados ATA brutos ficam em **Informações avançadas**. A ficha pública do MACROVIP MV240GB não documenta as unidades dos atributos SMART por firmware, por isso o disksonar mantém valores como o do ID `09` em formato bruto. A exceção é um disco rígido com muitos setores com defeito: a partir de 100 realocados (ID 5), 10 pendentes (ID 197) ou 10 incorrigíveis (ID 198), o painel passa a **Atenção** e diz qual é o problema. [Ficha do fabricante](https://macrovip.com/en/produto/ssd-macrovip-premium-240gb-2-5-sata-3-mv240gb/)

## Histórico e permissões

A previsão é uma extrapolação até 100% de desgaste usado. Exige pelo menos 24 horas entre leituras e aumento acima de zero de até dez pontos percentuais por dia. A previsão não se aplica a HDDs e não estima quando o disco falhará.

O histórico fica em `%APPDATA%\disksonar\historico.json`. A primeira execução sem arquivo próprio lê `%APPDATA%\chkdsk\historico.json`, preservando o arquivo legado. São guardados até 35 dias de amostras por disco. Uma regressão no contador inicia um novo segmento. Um histórico que não pode ser lido é renomeado para `historico.json.invalido`, e um novo começa. Se `APPDATA` estiver ausente, a pasta temporária do usuário é usada para o histórico.

O Windows costuma negar a leitura SMART a quem não é administrador. Quando isso acontece, o aplicativo pede a elevação uma vez. Se ela for cancelada, a janela continua disponível com os dados já obtidos. O suporte a SMART ainda depende do dispositivo, do driver e do adaptador.

## Controles

- Use **←** e **→** para mudar de disco. Use **Tab** para navegar entre os controles e **Enter** ou **Espaço** para acioná-los.
- Role com o mouse ou com **↑**, **↓**, **Page Up**, **Page Down**, **Home** e **End**.
- Em janela estreita, abra o menu **Discos** para acessar a lista e **Configurações**. **Esc** fecha o menu aberto.
- **Ctrl+E** exporta. **Q** ou **Esc** sai, e fechar a janela também encerra o aplicativo.
- Em **Configurações**, tema aceita Sistema, Claro e Escuro. Animações aceita Sistema, Ativadas e Desativadas. As preferências ficam em `%APPDATA%\disksonar\settings.json`.

## Exportar relatórios

Na barra de título, **Exportar** abre o diálogo de salvar do Windows. O arquivo que já existia fica intacto se a gravação falhar. O JSON reúne a leitura dos discos, o histórico e os atributos ATA. O CSV usa UTF-8 com BOM e protege campos de texto contra fórmulas de planilha. Os identificadores podem constar no JSON quando você decide exportar.
