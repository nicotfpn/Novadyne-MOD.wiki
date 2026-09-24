[Início](https://github.com/nicotfpn/Novadyne-MOD/wiki/Home) · [Receitas](https://github.com/nicotfpn/Novadyne-MOD/wiki/receitas) · [Máquinas](https://github.com/nicotfpn/Novadyne-MOD/wiki/maquinas) · [Materiais](https://github.com/nicotfpn/Novadyne-MOD/wiki/materiais) · [Valves](https://github.com/nicotfpn/Novadyne-MOD/wiki/valves) · [Progressão](https://github.com/nicotfpn/Novadyne-MOD/wiki/progressao) · [Como testar](https://github.com/nicotfpn/Novadyne-MOD/wiki/testar)

---

# Etched Silicon Wafer

![Etched Silicon Wafer](https://raw.githubusercontent.com/nicotfpn/Novadyne-MOD/main/wiki/assets/generated/icon_part_electronic_etched_silicon_wafer.png)

`novadyne:part_electronic_etched_silicon_wafer`

Wafer pronto e limpo. Por enquanto, a linha de produção termina aqui.

## Como obter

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

## Onde usar

Por enquanto, não entra em nenhuma outra receita.

<details>
<summary>Pegar este item em criativo</summary>

```mcfunction
/give @s novadyne:part_electronic_etched_silicon_wafer
```

</details>
