# DevOps 프로젝트: Dukie's Little Garden

- C반 / 202544901 / 만두하이

## 1. 개요
방명록 앱을 Kubernetes에 배포하고 GitHub Actions와 Argo CD로 연결했습니다.

`PR → GitHub Actions → GHCR → Git(manifest) → Argo CD → Kubernetes`

## 2. 사용 도구
| 도구 | 역할 |
|---|---|
| Docker | 이미지 빌드 |
| minikube | 로컬 Kubernetes |
| GitHub Actions | 검사, 이미지 빌드 |
| GHCR | 이미지 저장 |
| Argo CD | Git의 설정을 클러스터에 반영 |
| Redis | 방명록 데이터 저장 |

## 3. 결과
- 방명록 Pod 5개, Redis Pod 1개 Running
- Argo CD: Synced, Healthy
- ConfigMap을 PR로 변경해 제목과 색 적용
- Redis를 0개로 줄이면 방명록 Pod가 0/1이 되는 것을 확인

## 4. 실패 경험
### (1) Pod는 Running인데 500 에러
- 확인: `kubectl logs`, `git status`
- 원인: index.html이 삭제되어 이미지에 빠짐
- 조치: `git restore`, v2 이미지 빌드, 다시 배포
- 배운 점: Running이어도 서비스가 정상이라는 뜻은 아니다

### (2) CreateContainerConfigError
- 확인: `kubectl get pods`
- 원인: secret.yaml은 Git에 없어서 새 클러스터에 Secret이 없음
- 조치: Secret을 직접 apply, rollout restart
- 배운 점: GitOps는 Git에 있는 것만 만들어 준다

### (3) git push 거절
- 확인: `git fetch`, `git log HEAD..origin/main`
- 원인: GitHub에 Mac에는 없는 커밋이 있었음
- 조치: 강제 push 없이 저장소를 새로 clone
- 배운 점: 작업 전에 원격 상태를 먼저 확인한다

## 5. 실행 방법
```
minikube start --driver=docker
# Argo CD 설치 후
kubectl apply -f guestbook/k8s/secret.yaml   # Git에 없으므로 직접 준비
kubectl apply -f argocd-application.yaml
minikube service guestbook
```
