<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:12110D,100:3E4A30&height=230&section=header&text=Pingado&fontSize=64&fontColor=F2E8D8&fontAlignY=38&desc=Caf%C3%A9s%20especiais%20brasileiros%2C%20com%20origem%20e%20hist%C3%B3ria&descSize=18&descAlignY=58&descColor=CFD8A3" width="100%" alt="Pingado" />

<br />

<img src="https://img.shields.io/badge/STATUS-EM%20DESENVOLVIMENTO-CFD8A3?style=for-the-badge&labelColor=12110D" alt="Status: em desenvolvimento" />
<img src="https://img.shields.io/badge/PROJETO-PORTF%C3%93LIO-3E4A30?style=for-the-badge&labelColor=12110D" alt="Projeto: portfólio" />
<img src="https://img.shields.io/badge/BACKEND-SPRING%20BOOT-B69050?style=for-the-badge&labelColor=12110D" alt="Backend: Spring Boot" />
<img src="https://img.shields.io/badge/FRONTEND-NEXT.JS-924E30?style=for-the-badge&labelColor=12110D" alt="Frontend: Next.js" />

</div>

<br />

Pingado é uma plataforma de cafés especiais brasileiros. Conecta pequenas fazendas a quem quer sair do café de mercado, explicando de onde cada café vem, como foi produzido e o que esperar na xícara.

O projeto é desenvolvido como estudo de engenharia de software full stack: regras de negócio reais, arquitetura em camadas por domínio, autenticação, integração entre front e back e documentação.

---

## Sobre o produto

O cliente compra de três formas:

- **Assinatura da Curadoria**: todo mês, uma seleção de 2 a 4 cafés escolhida pelo time, com tema e texto do curador. Planos de 1, 2 ou 4 pacotes, com opção de pular o mês, pausar ou cancelar.
- **Monte sua caixa**: compra avulsa de 2 a 6 pacotes do catálogo, com desconto progressivo conforme a caixa cresce.
- **Presente**: assinatura de 3, 6 ou 12 meses para outra pessoa, resgatada por código.

Além dos cafés da casa, fazendas parceiras podem vender pela plataforma. Cada café passa por aprovação antes de entrar no catálogo, e o Pingado retém uma comissão sobre as vendas. A curadoria é sempre editorial: espaço nela não é vendido.

Para quem está começando, a plataforma explica o básico do café especial: origem, processo, torra, notas sensoriais e métodos de preparo.

---

## Repositórios

| Repositório | Descrição |
|---|---|
| [pingado-backend](https://github.com/Pingado-App/pingado-backend) | API REST: autenticação, catálogo, curadoria, assinaturas, caixa, presentes e pedidos |
| [pingado-frontend](https://github.com/Pingado-App/pingado-frontend) | Interface web da loja, área do cliente e painéis de parceiro e administrador |

---

## Stack

**Backend**
Java 21, Spring Boot 3.5, Spring Security com JWT e refresh token, Spring Data JPA, MySQL 8, Flyway, springdoc-openapi (Swagger), JUnit 5 e Mockito.

**Frontend**
Next.js, React, TypeScript e Tailwind CSS.

**Ferramentas**
Git, GitHub, Figma, IntelliJ IDEA e Docker (em configuração).

---

## Arquitetura

O backend é organizado por domínio de negócio, cada um com suas próprias camadas de controller, service, repository, entidade, DTO e mapper:

autenticação, usuário, origem, café, curadoria, plano, assinatura, caixa, presente, pedido, pagamento e notificação.

O banco é versionado com Flyway, e a comunicação entre domínios que não devem depender uns dos outros (como pagamento, pedido e presente) é feita por eventos.

---

## Status

| Etapa | Situação |
|---|---|
| Base, segurança e login | Concluída |
| Origem, cafés e curadoria | Concluída |
| Assinaturas, Monte sua caixa, presente e pedidos | Concluída |
| Quiz "Descubra seu café", avaliações, favoritos e guias de preparo | Planejada |
| Redesign e integração do frontend | Em andamento |
| Docker e deploy | Planejada |
| Versão mobile (React Native com Expo) | Planejada |

---

## Autor

**Daniel Erthal Dapper**
Estudante de Engenharia de Software na Univille e de Desenvolvimento de Sistemas no CentroWEG / SENAI.

[GitHub](https://github.com/DanielEDapper)

---

<sub>Projeto de estudo. Fazendas, pessoas e histórias citadas na plataforma são fictícias.</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:3E4A30,100:12110D&height=120&section=footer" width="100%" alt="" />
