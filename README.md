
## Análise Técnica: O Guia do Desafio
## O Guardião do Repositório
Título: Desafio Técnico: Guardian-Agent AI
Objetivo: Desenvolver um Agente de IA que realize code-reviews automáticos, focando em Clean Code e Segurança.
Requisitos Funcionais (Must-Have):
 * Webhook Integration: O sistema deve receber um evento de pull_request do GitHub.
 * Context Discovery: O agente deve ler apenas o diff (as mudanças) para otimizar tokens.
 * Agentic Thinking: O agente não deve apenas "resumir". Ele deve seguir este fluxo:
   * Analisar o código alterado.
   * Validar contra princípios SOLID.
   * Postar um comentário no GitHub sugerindo a refatoração específica.
 * IDE Agent Usage: Você deve usar Cursor ou Windsurf para desenvolver. Metade da avaliação será sobre como você utilizou os agentes da IDE para acelerar o desenvolvimento.
Stack Recomendada:
 * FastAPI (Python) ou NestJS (Node.js).
 * LangChain ou CrewAI (Orquestração).
 * GitHub Octokit (API).
 * Claude 3.5 Sonnet ou GPT-4o-mini (LLM).
