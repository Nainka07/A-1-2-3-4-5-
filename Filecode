# equivalence_relation.py
from copy import deepcopy
from collections import deque

N = 5  # 집합 A = {1,2,3,4,5}

def read_matrix():
    print("5x5 관계행렬을 행 단위로 입력하세요. 각 원소는 0 또는 1 (공백으로 구분). 예: 1 0 0 1 0")
    mat = []
    for i in range(N):
        while True:
            line = input(f"row {i+1}: ").strip().split()
            if len(line) != N:
                print("오류: 5개의 값을 입력하세요.")
                continue
            try:
                row = [1 if int(x) != 0 else 0 for x in line]
            except:
                print("숫자(0 또는 1)를 입력하세요.")
                continue
            mat.append(row)
            break
    return mat

def print_matrix(mat, title="Matrix"):
    print(f"\n{title}:")
    for row in mat:
        print(' '.join(map(str,row)))
    print()

def is_reflexive(mat):
    for i in range(N):
        if mat[i][i] != 1:
            return False
    return True

def is_symmetric(mat):
    for i in range(N):
        for j in range(N):
            if mat[i][j] != mat[j][i]:
                return False
    return True

def is_transitive(mat):
    # Warshall-like check: if (i,j) and (j,k) then must have (i,k)
    for i in range(N):
        for j in range(N):
            if mat[i][j]:
                for k in range(N):
                    if mat[j][k] and not mat[i][k]:
                        return False
    return True

def reflexive_closure(mat):
    m = deepcopy(mat)
    for i in range(N):
        m[i][i] = 1
    return m

def symmetric_closure(mat):
    m = deepcopy(mat)
    for i in range(N):
        for j in range(N):
            if m[i][j] or m[j][i]:
                m[i][j] = m[j][i] = 1
    return m

def transitive_closure(mat):
    # Warshall's algorithm
    m = deepcopy(mat)
    for k in range(N):
        for i in range(N):
            if m[i][k]:
                for j in range(N):
                    if m[k][j]:
                        if not m[i][j]:
                            m[i][j] = 1
    return m

def equivalence_classes(mat):
    # 동치류 계산: 간단하고 안전한 방법은 그래프 탐색
    # 대칭성은 동치 관계의 필요조건이나, 동치류를 정의하는 방식으로
    # "i ~ j"가 참이면 같은 클래스에 넣음. (매트릭스에 1이면 간선)
    visited = [False]*N
    classes = []
    for i in range(N):
        if not visited[i]:
            # BFS/DFS로 연결된 모든 노드 수집 (양방향 간선은 mat을 그대로 사용)
            q = deque([i])
            comp = set([i])
            visited[i] = True
            while q:
                u = q.popleft()
                for v in range(N):
                    # 관계가 양쪽 방향으로 보장되는 경우(동치관계)엔 mat[u][v]==1이면 같음.
                    # 비대칭 상태라도 "u->v" 관계를 동치류 수집에 포함하려면
                    # 대칭이 아닌 상태의 해석을 피하려고, "u와 v가 서로 연결되어 있거나"로 판단:
                    if (mat[u][v] == 1 or mat[v][u] == 1) and not visited[v]:
                        visited[v] = True
                        q.append(v)
                        comp.add(v)
            classes.append(sorted(list(comp)))
    # 결과를 1-based 원소로 변환
    classes_1based = [[x+1 for x in c] for c in classes]
    return classes_1based

def matrix_equal(a,b):
    for i in range(N):
        for j in range(N):
            if a[i][j] != b[i][j]:
                return False
    return True

def main():
    mat = read_matrix()
    print_matrix(mat, "입력한 관계행렬")

    r = is_reflexive(mat)
    s = is_symmetric(mat)
    t = is_transitive(mat)

    print("관계의 성질 판별 결과:")
    print(f" - 반사(reflexive): {'O' if r else 'X'}")
    print(f" - 대칭(symmetric): {'O' if s else 'X'}")
    print(f" - 추이(transitive): {'O' if t else 'X'}\n")

    if r and s and t:
        print("이 관계는 동치 관계입니다. 각 원소의 동치류:")
        classes = equivalence_classes(mat)
        for cls in classes:
            print(f" {{ {', '.join(map(str,cls))} }}")
    else:
        print("이 관계는 동치 관계가 아닙니다. 필요한 폐포를 만들어 보겠습니다.")

        # 반사 폐포
        if not r:
            rc = reflexive_closure(mat)
            print_matrix(mat, "원래 행렬 (반사 폐포 적용 전)")
            print_matrix(rc, "반사 폐포 적용 후")
            if matrix_equal(mat, rc):
                print("반사 폐포 적용으로 변하지 않았습니다.")
            else:
                print("반사 폐포 적용으로 변경되었습니다.")
        else:
            rc = deepcopy(mat)
            print("이미 반사성 만족(반사 폐포 불필요).")

        # 대칭 폐포
        if not s:
            sc = symmetric_closure(rc)  # 대칭 폐포는 반사폐포 결과를 기반으로 해도 괜찮음
            print_matrix(rc, "현재 행렬 (대칭 폐포 적용 전)")
            print_matrix(sc, "대칭 폐포 적용 후")
            if matrix_equal(rc, sc):
                print("대칭 폐포 적용으로 변하지 않았습니다.")
            else:
                print("대칭 폐포 적용으로 변경되었습니다.")
        else:
            sc = deepcopy(rc)
            print("이미 대칭성 만족(대칭 폐포 불필요).")

        # 추이 폐포
        if not t:
            tc = transitive_closure(sc)
            print_matrix(sc, "현재 행렬 (추이 폐포 적용 전)")
            print_matrix(tc, "추이 폐포(최소) 적용 후")
            if matrix_equal(sc, tc):
                print("추이 폐포 적용으로 변하지 않았습니다.")
            else:
                print("추이 폐포 적용으로 변경되었습니다.")
        else:
            tc = deepcopy(sc)
            print("이미 추이성 만족(추이 폐포 불필요).")

        # 최종 관계는 rc->sc->tc 순서로 적용된 결과 (반사→대칭→추이)
        final = tc
        print("\n최종적으로 얻어진 관계 (폐포들 적용 후):")
        print_matrix(final, "최종 관계행렬")

        # 다시 성질 판별
        r2 = is_reflexive(final)
        s2 = is_symmetric(final)
        t2 = is_transitive(final)
        print("폐포 적용 후 성질 판별 결과:")
        print(f" - 반사: {'O' if r2 else 'X'}")
        print(f" - 대칭: {'O' if s2 else 'X'}")
        print(f" - 추이: {'O' if t2 else 'X'}\n")

        if r2 and s2 and t2:
            print("폐포 적용 후 이 관계는 동치 관계가 되었습니다. 동치류:")
            classes = equivalence_classes(final)
            for cls in classes:
                print(f" {{ {', '.join(map(str,cls))} }}")
        else:
            print("주의: 폐포 적용 후에도 모든 성질을 만족하지 못했습니다.")
            print("현재 행렬로 가능한 동치류(연결성 기준) 출력:")
            classes = equivalence_classes(final)
            for cls in classes:
                print(f" {{ {', '.join(map(str,cls))} }}")

if __name__ == "__main__":
    main()
