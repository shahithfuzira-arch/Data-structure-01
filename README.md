from collections import deque

graph = {
    'A': ['B', 'C'],
    'B': ['D', 'E'],
    'C': ['F'],
    'D': [],
    'E': [],
    'F': []
}

visited = set()
queue = deque()

def bfs(start):
    visited.add(start)
    queue.append(start)

    

bfs('A')
A B C D E F
