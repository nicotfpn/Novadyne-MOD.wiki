[Início](https://github.com/nicotfpn/Novadyne-MOD/wiki/Home) · [Receitas](https://github.com/nicotfpn/Novadyne-MOD/wiki/receitas) · [Máquinas](https://github.com/nicotfpn/Novadyne-MOD/wiki/maquinas) · [Materiais](https://github.com/nicotfpn/Novadyne-MOD/wiki/materiais) · [Valves](https://github.com/nicotfpn/Novadyne-MOD/wiki/valves) · [Progressão](https://github.com/nicotfpn/Novadyne-MOD/wiki/progressao) · [Como testar](https://github.com/nicotfpn/Novadyne-MOD/wiki/testar)

---

# Processor

![Processor](https://raw.githubusercontent.com/nicotfpn/Novadyne-MOD/main/wiki/assets/generated/icon_processor.png)

`novadyne:processor`

## Operação

| Propriedade | Valor |
| --- | --- |
| Capacidade | 25.000 FE |
| Consumo | 50 FE/t |
| Duração | 150 ticks / 7.5 s |
| Energia por ciclo | 7.500 FE |

Tempos consideram 20 ticks por segundo. Recebe energia, mas não fornece energia a outros blocos. Se faltar energia durante o trabalho, o progresso volta a zero.

**Slots:** três entradas (Silicon Wafer, Copper Layer, Base Wafer), saída e valve. A valve ainda não aplica bônus nesta máquina.

## Como obter

### Processor

![Grade ou processo para Processor](https://raw.githubusercontent.com/nicotfpn/Novadyne-MOD/main/wiki/assets/generated/processor.png)

| Quantidade | Ingrediente |
| ---: | --- |
| 2 | Redstone |
| 1 | [Copper Layer](https://github.com/nicotfpn/Novadyne-MOD/wiki/part_copper_layer) |
| 2 | [Silicon Wafer](https://github.com/nicotfpn/Novadyne-MOD/wiki/part_silicon_wafer) |
| 1 | [Wafer Press](https://github.com/nicotfpn/Novadyne-MOD/wiki/wafer_press) |
| 2 | Barra de ferro |
| 1 | Barra de ouro |

**Resultado:** 1 × [Processor](https://github.com/nicotfpn/Novadyne-MOD/wiki/processor).

<details>
<summary>Ver no código</summary>

[Receita JSON](https://github.com/nicotfpn/Novadyne-MOD/blob/main/src/main/resources/data/novadyne/recipe/processor.json)

</details>

## Onde usar

- Craft de [Lithography](https://github.com/nicotfpn/Novadyne-MOD/wiki/litografia).

## O que dá para fazer

### Montar circuito eletrônico

![Montar circuito eletrônico: entradas e saídas](https://raw.githubusercontent.com/nicotfpn/Novadyne-MOD/main/wiki/assets/generated/montar_circuito.png)

| Quantidade | Ingrediente |
| ---: | --- |
| 1 | [Silicon Wafer](https://github.com/nicotfpn/Novadyne-MOD/wiki/part_silicon_wafer) |
| 1 | [Copper Layer](https://github.com/nicotfpn/Novadyne-MOD/wiki/part_copper_layer) |
| 1 | [Base Wafer](https://github.com/nicotfpn/Novadyne-MOD/wiki/part_base_wafer) |

**Resultado:** 1 × [Stacked Electronic Circuit](https://github.com/nicotfpn/Novadyne-MOD/wiki/stacked_electronic_circuit).

Coloque **Silicon Wafer, Copper Layer e Base Wafer nos três slots de entrada, da esquerda para a direita**. Consome 1 de cada.

<details>
<summary>Ver no código</summary>

[Lógica da máquina](https://github.com/nicotfpn/Novadyne-MOD/blob/main/src/main/java/com/novadyne/common/blockentity/ProcessorBlockEntity.java)

</details>



<details>
<summary>Pegar este item em criativo</summary>

```mcfunction
/give @s novadyne:processor
```

</details>
