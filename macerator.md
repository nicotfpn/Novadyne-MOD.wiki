[Início](https://github.com/nicotfpn/Novadyne-MOD/wiki/Home) · [Receitas](https://github.com/nicotfpn/Novadyne-MOD/wiki/receitas) · [Máquinas](https://github.com/nicotfpn/Novadyne-MOD/wiki/maquinas) · [Materiais](https://github.com/nicotfpn/Novadyne-MOD/wiki/materiais) · [Valves](https://github.com/nicotfpn/Novadyne-MOD/wiki/valves) · [Progressão](https://github.com/nicotfpn/Novadyne-MOD/wiki/progressao) · [Como testar](https://github.com/nicotfpn/Novadyne-MOD/wiki/testar)

---

# Macerator

![Macerator](https://raw.githubusercontent.com/nicotfpn/Novadyne-MOD/main/wiki/assets/generated/icon_macerator.png)

`novadyne:macerator`

## Operação

| Propriedade | Valor |
| --- | --- |
| Capacidade | 10.000 FE |
| Consumo | 20 FE/t |
| Duração | 120 ticks / 6 s |
| Energia por ciclo | 2.400 FE |

Tempos consideram 20 ticks por segundo. Recebe energia, mas não fornece energia a outros blocos. Se faltar energia durante o trabalho, o progresso volta a zero.

**Slots:** entrada, saída e valve. A valve ainda não aplica bônus nesta máquina. A reciclagem exige output vazio.

## Como obter

### Macerator

![Grade ou processo para Macerator](https://raw.githubusercontent.com/nicotfpn/Novadyne-MOD/main/wiki/assets/generated/macerator.png)

| Quantidade | Ingrediente |
| ---: | --- |
| 5 | Barra de ferro |
| 1 | Fornalha |
| 2 | Barra de cobre |
| 1 | Redstone |

**Resultado:** 1 × [Macerator](https://github.com/nicotfpn/Novadyne-MOD/wiki/macerator).

<details>
<summary>Ver no código</summary>

[Receita JSON](https://github.com/nicotfpn/Novadyne-MOD/blob/main/src/main/resources/data/novadyne/recipe/macerator.json)

</details>

## Onde usar

- Craft de [Wafer Press](https://github.com/nicotfpn/Novadyne-MOD/wiki/wafer_press).

## O que dá para fazer

### Moer argila

![Moer argila: entradas e saídas](https://raw.githubusercontent.com/nicotfpn/Novadyne-MOD/main/wiki/assets/generated/macerar_argila.png)

| Quantidade | Ingrediente |
| ---: | --- |
| 1 | Bola de argila |

**Resultado:** 1 × [Ceramic Powder](https://github.com/nicotfpn/Novadyne-MOD/wiki/ceramic_powder).

Consome 1 bola de argila. Deixe espaço para Ceramic Powder na saída.

<details>
<summary>Ver no código</summary>

[Lógica da máquina](https://github.com/nicotfpn/Novadyne-MOD/blob/main/src/main/java/com/novadyne/common/blockentity/MaceratorBlockEntity.java)

</details>

### Reciclar wafer com falha

![Reciclar wafer com falha: entradas e saídas](https://raw.githubusercontent.com/nicotfpn/Novadyne-MOD/main/wiki/assets/generated/reciclar_wafer.png)

| Quantidade | Ingrediente |
| ---: | --- |
| 1 | [Failed Silicon Wafer](https://github.com/nicotfpn/Novadyne-MOD/wiki/part_electronic_failed_silicon_wafer) |

**Resultados possíveis:** 1 × [Copper Layer](https://github.com/nicotfpn/Novadyne-MOD/wiki/part_copper_layer) **ou** 1 × [Base Wafer](https://github.com/nicotfpn/Novadyne-MOD/wiki/part_base_wafer).

**50% para cada resultado**, um item por ciclo. Retire o que estiver na saída antes de começar.

<details>
<summary>Ver no código</summary>

[Lógica da máquina](https://github.com/nicotfpn/Novadyne-MOD/blob/main/src/main/java/com/novadyne/common/blockentity/MaceratorBlockEntity.java)

</details>



<details>
<summary>Pegar este item em criativo</summary>

```mcfunction
/give @s novadyne:macerator
```

</details>
