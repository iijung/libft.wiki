# Info
```c
typedef struct s_list
{
    void            *content;
    struct s_list   *next;
}                   t_list;

int     ft_lstsize(t_list *lst);
t_list  *ft_lstlast(t_list *lst);
t_list  *ft_lstnew(void *content);
```

# Add
```c
void    ft_lstadd_front(t_list **lst, t_list *new);
void    ft_lstadd_back(t_list **lst, t_list *new);
```

### Checklist
- [ ] 원본 리스트에 새로운 노드 또는 리스트를 추가하는 경우 두 함수 모두 일관된 동작을 수행하는지 확인 필요

# Delete
```c
void    ft_lstdelone(t_list *lst, void (*del)(void*));
void    ft_lstclear(t_list **lst, void (*del)(void*));
```

### Checklist
- [ ] 노드의 content를 먼저 해제한 후 노드를 해제해야 한다.
- [ ] 노드의 content를 해제할 때는 사용자가 전달한 `del` 함수를 호출한다. (free 호출 금지!)
  - `del == NULL`인 경우, `content = NULL`만 수행한다.
  - `del != NULL`인 경우, `del(content); content = NULL`을 수행한다.

# Iterator
```c
void    ft_lstiter(t_list *lst, void (*f)(void *));
t_list  *ft_lstmap(t_list *lst, void *(*f)(void *), void (*del)(void *));
```

### Checklist
- [ ] tail을 저장하지 않고 매번 처음부터 탐색하여 속도가 느리진 않은지 확인 필요
- [ ] `node = ft_lstnew(f(lst->content))`와 같이 수행하는 경우 포인터 누실 발생하므로 주의!
  - ft_lstnew에서 노드 할당에 실패하면 f에서 할당한 데이터의 포인터가 사라질 수 있음