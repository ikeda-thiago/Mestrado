# Explorando Devito: uma Abordagem para Otimizar a Resolução de Escoamentos Viscosos por Diferenças Finitas

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Devito](https://img.shields.io/badge/Devito-Scientific_Computing-blue)
![PETSc](https://img.shields.io/badge/PETSc-Linear_Solvers-orange)
![Status](https://img.shields.io/badge/Status-Concluído-success)

## Sobre o repositório

Este repositório reúne os códigos computacionais desenvolvidos durante o mestrado em Matemática Aplicada e Computacional da Universidade Estadual Paulista (UNESP), campus de Presidente Prudente.

O trabalho investiga a utilização do Devito na resolução numérica de equações diferenciais parciais por meio do Método de Diferenças Finitas, com ênfase em aplicações de Fluidodinâmica Computacional (CFD).

## Informações acadêmicas

- **Autor:** Thiago Burgo Ikeda
- **Orientadora:** Profa. Dra. Gilcilene Sanchez de Paulo
- **Instituição:** FCT/UNESP
- **Programa:** Pós-Graduação em Matemática Aplicada e Computacional (PosMAC)
- **Período:** 2024–2026
- **Financiamento:** CAPES

## Objetivos

- Investigar a utilização do Devito na resolução numérica de equações diferenciais parciais.
- Explorar a geração automatizada de códigos de diferenças finitas.
- Implementar a formulação corrente-vorticidade das equações de Navier-Stokes.
- Investigar a integração do PETSc ao Devito para a resolução de sistemas lineares.
- Contribuir para a reprodutibilidade de simulações numéricas.

## Problemas estudados

- Equações diferenciais parciais parabólicas;
- Equações diferenciais parciais hiperbólicas;
- Equações diferenciais parciais elípticas;
- Equação de Poisson;
- Equações de Navier-Stokes;
- Problema da cavidade com tampa móvel (lid-driven cavity).

## Ferramentas computacionais

- [Python](https://www.python.org/)
- [Devito](https://www.devitoproject.org/)
- [PETSc](https://petsc.org/)

## Organização do repositório

Os códigos estão organizados de acordo com os problemas
matemáticos investigados na dissertação.

| Problema | Descrição | Códigos |
|---|---|---|
| EDP Parabólica | Equação de difusão com diferentes termos fonte | [Acessar](./Códigos/Problemas%20Clássicos/EDP%20Parabólica) |
| EDP Hiperbólica | Problemas de convecção em uma e duas dimensões | [Acessar](./Códigos/Problemas%20Clássicos/EDP%20Hiperbólica) |
| EDP Elíptica | Equação de Poisson em duas e três dimensões | [Acessar](./Códigos/Problemas%20Clássicos/EDP%20Elíptica) |
| Navier-Stokes | Problema da cavidade com tampa móvel utilizando a formulação corrente-vorticidade | [Acessar](./Códigos/Navier-Stokes/Cavidade%20Lid-Driven) |
| Integração Devito e PETSc | Comparação entre a técnica de pseudo-transiente e a resolução de sistemas lineares com PETSc | [Acessar](./Códigos/PETSc) |

Cada diretório contém os códigos correspondentes e uma
descrição dos problemas matemáticos investigados.

## Resultados numéricos

Nesta seção são apresentados alguns dos principais
resultados numéricos obtidos durante o desenvolvimento
da dissertação, contemplando problemas clássicos de
equações diferenciais parciais e aplicações em
Fluidodinâmica Computacional.

### 1. Equações de Navier-Stokes — Cavidade com tampa móvel

O problema da cavidade com tampa móvel (*lid-driven
cavity*) foi resolvido utilizando a formulação
corrente-vorticidade das equações de Navier-Stokes
e o Método de Diferenças Finitas implementado em Devito.

As figuras apresentam a função corrente e o campo
de velocidades para diferentes números de Reynolds.

| Re = 100 | Re = 400 | Re = 10.000 |
|:---:|:---:|:---:|
| <img src="Resultados/Cavidade/re100.png" width="280"> | <img src="Resultados/Cavidade/re400.png" width="280"> | <img src="Resultados/Cavidade/re10000.png" width="280"> |
| Malha 129 × 129 | Malha 129 × 129 | Malha 257 × 257 |

#### Vórtices secundários

Detalhamento das linhas de corrente na região
inferior da cavidade para Re = 10.000.

<p align="center">
  <img src="Resultados/Cavidade/re10000_corner.png"
       width="500">
</p>

### 2. Equação de difusão — EDP parabólica

Resolução numérica da equação de difusão considerando
diferentes termos fonte e comparação com soluções
analíticas.

| Solução numérica | Comparação numérica e analítica |
|:---:|:---:|
| <img src="Resultados/Difusao/solucao_3d.png" width="420"> | <img src="Resultados/Difusao/comparacao_analitica.png" width="420"> |

### 3. Equação de convecção — EDP hiperbólica

Investigação de métodos numéricos aplicados a problemas
de transporte em uma e duas dimensões.

#### Convecção unidimensional

Comparação entre aproximações numéricas e a solução
analítica do problema de convecção.

<p align="center">
  <img src="Resultados/Conveccao/conveccao_1d.png"
       width="650">
</p>

#### Convecção bidimensional

Evolução temporal da solução numérica obtida com Devito.

<p align="center">
  <img src="Resultados/Conveccao/conveccao_2d.gif"
       width="600">
</p>

### 4. Equação de Poisson — EDP elíptica

Resolução numérica da equação de Poisson em duas
e três dimensões espaciais, com comparação entre
as soluções numéricas e analíticas.

| Poisson 2D | Poisson 3D |
|:---:|:---:|
| <img src="Resultados/Poisson/poisson_2d.png" width="420"> | <img src="Resultados/Poisson/poisson_3d.png" width="420"> |

### 5. Integração Devito e PETSc

Investigação da integração da biblioteca PETSc ao
Devito para a resolução de sistemas lineares
provenientes da discretização da equação de Poisson.

São consideradas duas abordagens:

- Formulação pseudo-transiente utilizando Devito;
- Resolução do sistema linear utilizando Devito e PETSc.

| Devito — Pseudo-transiente | Devito + PETSc |
|:---:|:---:|
| <img src="Resultados/PETSc/devito.png" width="420"> | <img src="Resultados/PETSc/devito_petsc.png" width="420"> |

---

Os resultados completos, as formulações matemáticas,
as discretizações e as análises numéricas encontram-se
na dissertação de mestrado associada a este repositório.

## Como citar

Ao utilizar os códigos deste repositório em trabalhos acadêmicos, recomenda-se citar a dissertação:

IKEDA, T. B. Explorando Devito: uma Abordagem para Otimizar a Resolução de Escoamentos Viscosos por Diferenças Finitas. Dissertação (Mestrado em Matemática Aplicada e Computacional) - Faculdade de Ciências e Tecnologia, Universidade Estadual Paulista, Presidente Prudente, 2026.

## Agradecimentos

O presente trabalho contou com o apoio da Coordenação
de Aperfeiçoamento de Pessoal de Nível Superior (CAPES).

Agradecimentos à Profa. Dra. Gilcilene Sanchez de Paulo,
pela orientação durante o desenvolvimento da pesquisa.

Agradecimentos especiais a
[Zoe Leibowitz](https://github.com/ZoeLeibowitz),
do Imperial College London, pelo suporte e pelas
contribuições relacionadas à integração experimental
entre Devito e PETSc.

## Contato

- [Currículo Lattes](https://lattes.cnpq.br/3601272245939146)
- [ORCID](https://orcid.org/0000-0002-8219-1749)
- [GitHub](https://github.com/ikeda-thiago)
