# Descomplicando Kubernetes - Day 2 🚀

Este repositório contém os exercícios e manifestos desenvolvidos durante o **Day 2** do treinamento Descomplicando Kubernetes da [LINUXtips](https://www.linuxtips.io/).

## 🧠 O que foi aprendido
Nesta etapa, o foco foi entender a unidade fundamental do Kubernetes: o **Pod**. Os principais conceitos explorados foram:
- **Criação de Pods:** Diferença entre comandos imperativos (`kubectl run`) e declarativos (`kubectl apply -f`).
- **Multi-container Pods:** Como rodar mais de um container no mesmo Pod e como eles compartilham a rede (`localhost`) e volumes.
- **Gerenciamento de Recursos:** Definição de `requests` (garantia mínima) e `limits` (teto máximo) de CPU e Memória para evitar que um container consuma todos os recursos do nó.
- **Volumes Temporários:** Utilização de `emptyDir` para compartilhamento de dados entre containers de um mesmo Pod.
- **Troubleshooting:** Uso intensivo de `kubectl describe`, `kubectl logs` e `kubectl exec` para diagnosticar erros como `ImagePullBackOff` e conflitos de porta.

## 🏠 Lição de Casa: Otimização de Pods
Como desafio extra, o manifesto original do Pod foi otimizado para seguir padrões de produção, garantindo maior resiliência e disponibilidade.

### Implementações Realizadas:
- **Liveness Probe:** Configurada para verificar a saúde da aplicação. Se o container travar, o Kubernetes o reiniciará automaticamente.
- **Readiness Probe:** Adicionada para garantir que o tráfego só seja enviado ao container quando ele estiver totalmente pronto para responder.
- **PriorityClass:** Criação de uma classe de prioridade para garantir que este Pod seja priorizado pelo Scheduler em cenários de escassez de recursos no cluster.
- **Políticas de Segurança:** Ajustes básicos de `securityContext`.

---

## 🛠️ Como rodar os manifestos
1. Certifique-se de ter um cluster [Kind](https://kind.sigs.k8s.io/) rodando.
2. Aplique a PriorityClass:
   ```bash
   kubectl apply -f high-priority.yaml
   ```
3. Aplique o manifesto do Pod:
   ```bash
   kubectl apply -f pod-limitado.yaml
   ```