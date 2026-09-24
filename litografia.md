[Início](https://github.com/nicotfpn/Novadyne-MOD/wiki/Home) · [Receitas](https://github.com/nicotfpn/Novadyne-MOD/wiki/receitas) · [Máquinas](https://github.com/nicotfpn/Novadyne-MOD/wiki/maquinas) · [Materiais](https://github.com/nicotfpn/Novadyne-MOD/wiki/materiais) · [Valves](https://github.com/nicotfpn/Novadyne-MOD/wiki/valves) · [Progressão](https://github.com/nicotfpn/Novadyne-MOD/wiki/progressao) · [Como testar](https://github.com/nicotfpn/Novadyne-MOD/wiki/testar)

---

# Lithography

![Lithography](https://raw.githubusercontent.com/nicotfpn/Novadyne-MOD/main/wiki/assets/generated/icon_litografia.png)

`novadyne:litografia`

## Operação

| Propriedade | Valor |
| --- | --- |
| Capacidade | 20.000 FE |
| Consumo | 40 FE/t |
| Duração | 120 ticks / 6 s |
| Energia por ciclo | 4.800 FE |

Tempos consideram 20 ticks por segundo. Recebe energia, mas não fornece energia a outros blocos. Se faltar energia durante o trabalho, o progresso volta a zero.

**Slots:** entrada, balde, valve e saída. A valve afeta apenas a chance da gravação. Na limpeza, o balde vazio permanece no slot do balde.

## Como obter

### Lithography

![Grade ou processo para Lithography](https://raw.githubusercontent.com/nicotfpn/Novadyne-MOD/main/wiki/assets/generated/litografia.png)

| Quantidade | Ingrediente |
| ---: | --- |
| 2 | Vidro |
| 1 | [Stacked Electronic Circuit](https://github.com/nicotfpn/Novadyne-MOD/wiki/stacked_electronic_circuit) |
| 2 | [Pure Silicon](https://github.com/nicotfpn/Novadyne-MOD/wiki/pure_silicon) |
| 1 | Balde de água |
| 2 | Barra de ferro |
| 1 | [Processor](https://github.com/nicotfpn/Novadyne-MOD/wiki/processor) |

**Resultado:** 1 × [Lithography](https://github.com/nicotfpn/Novadyne-MOD/wiki/litografia).

O balde vazio retorna após o craft.

<details>
<summary>Ver no código</summary>

[Receita JSON](https://github.com/nicotfpn/Novadyne-MOD/blob/main/src/main/resources/data/novadyne/recipe/litografia.json)

</details>

## Onde usar

Por enquanto, não entra em nenhuma outra receita.

## O que dá para fazer

### Gravar circuito

![Gravar circuito: entradas e saídas](https://raw.githubusercontent.com/nicotfpn/Novadyne-MOD/main/wiki/assets/generated/gravar_wafer.png)

| Quantidade | Ingrediente |
| ---: | --- |
| 1 | [Stacked Electronic Circuit](https://github.com/nicotfpn/Novadyne-MOD/wiki/stacked_electronic_circuit) |

**Resultados possíveis:** 1 × [Dirty Silicon Wafer](https://github.com/nicotfpn/Novadyne-MOD/wiki/part_electronic_dirty_silicon_wafer) **ou** 1 × [Failed Silicon Wafer](https://github.com/nicotfpn/Novadyne-MOD/wiki/part_electronic_failed_silicon_wafer).

A chance depende da Valve Tier (consulte o guia Valves na navegação). Sem valve equivale ao tier 1: 70% de sucesso. Tier 7: 95%. A saída precisa estar vazia. Não consome água neste estágio.

<details>
<summary>Ver no código</summary>

[Lógica da máquina](https://github.com/nicotfpn/Novadyne-MOD/blob/main/src/main/java/com/novadyne/common/blockentity/LitografiaBlockEntity.java)

</details>

### Limpar wafer com água

![Limpar wafer com água: entradas e saídas](https://raw.githubusercontent.com/nicotfpn/Novadyne-MOD/main/wiki/assets/generated/limpar_wafer.png)

| Quantidade | Ingrediente |
| ---: | --- |
| 1 | [Dirty Silicon Wafer](https://github.com/nicotfpn/Novadyne-MOD/wiki/part_electronic_dirty_silicon_wafer) |
| 1 | Balde de água |

**Resultado:** 1 × [Etched Silicon Wafer](https://github.com/nicotfpn/Novadyne-MOD/wiki/part_electronic_etched_silicon_wafer) + 1 × Balde vazio.

O wafer limpo vai para o output. O balde vazio retorna ao slot de água. Se o reservatório tiver ao menos 1000 mB, a máquina usa primeiro a água encanada e preserva o balde.

<details>
<summary>Ver no código</summary>

[Lógica da máquina](https://github.com/nicotfpn/Novadyne-MOD/blob/main/src/main/java/com/novadyne/common/blockentity/LitografiaBlockEntity.java)

</details>

### Limpar wafer com água encanada

![Limpar wafer com água encanada: entradas e saídas](https://raw.githubusercontent.com/nicotfpn/Novadyne-MOD/main/wiki/assets/generated/limpar_wafer_cabo.png)

| Quantidade | Ingrediente |
| ---: | --- |
| 1 | [Dirty Silicon Wafer](https://github.com/nicotfpn/Novadyne-MOD/wiki/part_electronic_dirty_silicon_wafer) |
| 1 | [Water Sink](https://github.com/nicotfpn/Novadyne-MOD/wiki/water_sink) |
| 1 | [Fluid Pipe](https://github.com/nicotfpn/Novadyne-MOD/wiki/fluid_pipe) |

**Resultado:** 1 × [Etched Silicon Wafer](https://github.com/nicotfpn/Novadyne-MOD/wiki/part_electronic_etched_silicon_wafer).

Instale o Water Sink e conecte uma linha de cabos de fluido à Lithography. Eles são infraestrutura e não são consumidos. O reservatório guarda até 4000 mB; cada wafer usa 1000 mB. A máquina ainda precisa de energia FE e espaço no output.

<details>
<summary>Ver no código</summary>

[Lógica da máquina](https://github.com/nicotfpn/Novadyne-MOD/blob/main/src/main/java/com/novadyne/common/blockentity/LitografiaBlockEntity.java)

</details>



<details>
<summary>Pegar este item em criativo</summary>

```mcfunction
/give @s novadyne:litografia
```

</details>
