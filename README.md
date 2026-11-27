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

### Equações diferenciais parciais hiperbólicas

Resultados das simulações numéricas dos problemas
de convecção utilizando o Devito.

| Simulação original | Simulação modificada |
|:---:|:---:|
| ![Simulação original](./Códigos/Problemas%20Clássicos/EDP%20Hiperbólica/GIFs/wave_propagation_3d.gif) | ![Simulação modificada](./Códigos/Problemas%20Clássicos/EDP%20Hiperbólica/GIFs/modified_wave_propagation_3d.gif) |

### Integração Devito e PETSc

Resultados numéricos da equação de Poisson obtidos
com as abordagens investigadas na dissertação.

| Devito — Pseudo-transiente | Devito + PETSc |
|:---:|:---:|
| ![Devito](./Códigos/PETSc/11_devito.png) | ![PETSc](./Códigos/PETSc/21_petsc.png) |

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
