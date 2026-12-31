# simulador-de-memoria-cache
/*
 * PROJETO 3: Simulador de Cache LRU (Least Recently Used)
 * Implementacao de Cache de Alta Performance com Tabela Hash e Lista Duplamente Encadeada
 * Discente: Lazaro Pereira Ferreira
 * Disciplina: Estrutura de Dados - UFPA
 * Referencia: Celes, Cerqueira e Rangel (2016)
 */

#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* =========================================================================
 * ESTRUTURAS DE DADOS (Capitulo 9: Tipos Estruturados)
 * ========================================================================= */

typedef struct Node {
    int key;
    int value;
    struct Node *prev;       /* Ponteiro para o no anterior na lista LRU */
    struct Node *next;       /* Ponteiro para o proximo no na lista LRU */
    struct Node *hash_next;  /* Ponteiro para encadeamento de colisoes na Tabela Hash */
} Node;

typedef struct LRUCache {
    int capacity;            /* Capacidade maxima da cache */
    int size;                /* Quantidade atual de elementos */
    int num_buckets;         /* Quantidade de baldes (buckets) da Tabela Hash */
    Node *head;              /* Mais recentemente utilizado (MRU) */
    Node *tail;              /* Menos recentemente utilizado (LRU) */
    Node **buckets;          /* Vetor de ponteiros para os baldes da Tabela Hash */
} LRUCache;

/* =========================================================================
 * FUNCOES AUXILIARES INTERNAS
 * ========================================================================= */

/* Funcao de dispersao (Hash) que trata chaves positivas e negativas em O(1) */
static int hash_function(int key, int num_buckets) {
    int h = key % num_buckets;
    return (h < 0) ? (h + num_buckets) : h;
}

/* Remove um no da Lista Duplamente Encadeada sem desalocar memoria - O(1) */
static void list_remove(LRUCache *cache, Node *node) {
    if (node->prev != NULL) {
        node->prev->next = node->next;
    } else {
        cache->head = node->next;
    }

    if (node->next != NULL) {
        node->next->prev = node->prev;
    } else {
        cache->tail = node->prev;
    }

    node->prev = NULL;
    node->next = NULL;
}

/* Insere um no na cabeca (head - mais recente) da Lista Duplamente Encadeada - O(1) */
static void list_insert_head(LRUCache *cache, Node *node) {
    node->prev = NULL;
    node->next = cache->head;

    if (cache->head != NULL) {
        cache->head->prev = node;
    } else {
        cache->tail = node;
    }
    cache->head = node;
}

/* Move um no existente para a cabeca (promocao de recencia) - O(1) */
static void list_move_to_head(LRUCache *cache, Node *node) {
    if (cache->head == node) {
        return;
    }
    list_remove(cache, node);
    list_insert_head(cache, node);
}

/* Busca um no pela chave na Tabela Hash - O(1) medio */
static Node* hash_find(LRUCache *cache, int key) {
    int idx = hash_function(key, cache->num_buckets);
    Node *curr = cache->buckets[idx];
    while (curr != NULL) {
        if (curr->key == key) {
            return curr;
        }
        curr = curr->hash_next;
    }
    return NULL;
}

/* Insere um no no balde correspondente da Tabela Hash - O(1) */
static void hash_insert(LRUCache *cache, Node *node) {
    int idx = hash_function(node->key, cache->num_buckets);
    node->hash_next = cache->buckets[idx];
    cache->buckets[idx] = node;
}

/* Remove um no da Tabela Hash - O(1) medio */
static void hash_remove(LRUCache *cache, Node *node) {
    int idx = hash_function(node->key, cache->num_buckets);
    Node *curr = cache->buckets[idx];
    Node *prev = NULL;

    while (curr != NULL) {
        if (curr == node) {
            if (prev == NULL) {
                cache->buckets[idx] = curr->hash_next;
            } else {
                prev->hash_next = curr->hash_next;
            }
            curr->hash_next = NULL;
            return;
        }
        prev = curr;
        curr = curr->hash_next;
    }
}

/* =========================================================================
 * INTERFACE OBRIGATORIA DA CACHE LRU
 * ========================================================================= */

/* Cria e inicializa a Cache LRU com a capacidade especificada */
LRUCache* lru_create(int capacity) {
    if (capacity <= 0) {
        return NULL;
    }

    LRUCache *cache = (LRUCache*) malloc(sizeof(LRUCache));
    if (cache == NULL) {
        return NULL;
    }

    cache->capacity = capacity;
    cache->size = 0;
    /* Define numero de baldes proporcional a capacidade para manter fator de carga baixo */
    cache->num_buckets = (capacity * 2) + 1;
    cache->head = NULL;
    cache->tail = NULL;

    cache->buckets = (Node**) calloc((size_t)cache->num_buckets, sizeof(Node*));
    if (cache->buckets == NULL) {
        free(cache);
        return NULL;
    }

    return cache;
}

/* Consulta uma chave na cache em O(1). Retorna o valor ou -1 se nao encontrada */
int lru_get(LRUCache *cache, int key) {
    if (cache == NULL) {
        return -1;
    }

    Node *node = hash_find(cache, key);
    if (node == NULL) {
        return -1;
    }

    /* Promove o no acessado para a cabeca (mais recente) */
    list_move_to_head(cache, node);
    return node->value;
}

/* Insere ou atualiza um par (chave, valor) na cache em O(1) */
void lru_put(LRUCache *cache, int key, int value) {
    if (cache == NULL) {
        return;
    }

    Node *existing = hash_find(cache, key);

    /* Caso 1: Chave ja existe -> atualiza valor e promove para head */
    if (existing != NULL) {
        existing->value = value;
        list_move_to_head(cache, existing);
        printf("[ATUALIZACAO] Chave %d atualizada para valor %d e promovida para o inicio.\n", key, value);
        return;
    }

    /* Caso 2: Cache cheia -> remove o elemento menos recente (tail) */
    if (cache->size == cache->capacity) {
        Node *evicted = cache->tail;
        if (evicted != NULL) {
            printf("[EVICCAO LRU] Cache cheia! Removendo chave %d (valor %d) da cauda.\n",
                   evicted->key, evicted->value);
            list_remove(cache, evicted);
            hash_remove(cache, evicted);
            free(evicted);
            cache->size--;
        }
    }

    /* Cria e insere o novo no na cabeca da lista e na tabela hash */
    Node *new_node = (Node*) malloc(sizeof(Node));
    if (new_node == NULL) {
        printf("[ERRO] Falha de alocacao de memoria ao inserir chave %d.\n", key);
        return;
    }

    new_node->key = key;
    new_node->value = value;
    new_node->prev = NULL;
    new_node->next = NULL;
    new_node->hash_next = NULL;

    list_insert_head(cache, new_node);
    hash_insert(cache, new_node);
    cache->size++;

    printf("[INSERCAO] Par (chave=%d, valor=%d) inserido na cabeca da cache.\n", key, value);
}

/* Libera toda a memoria alocada pela cache */
void lru_free(LRUCache *cache) {
    if (cache == NULL) {
        return;
    }

    Node *curr = cache->head;
    while (curr != NULL) {
        Node *next = curr->next;
        free(curr);
        curr = next;
    }

    free(cache->buckets);
    free(cache);
}

/* Exibe o estado visual da Lista Duplamente Encadeada e da Tabela Hash */
void lru_print_cache(LRUCache *cache) {
    if (cache == NULL) {
        printf("\n[AVISO] Cache nao inicializada.\n");
        return;
    }

    printf("\n============================================================\n");
    printf(" ESTADO ATUAL DA CACHE LRU (Ocupacao: %d / %d)\n", cache->size, cache->capacity);
    printf("============================================================\n");

    /* 1. Visualizacao da Lista Duplamente Encadeada (MRU -> LRU) */
    printf("\n[1] Lista Duplamente Encadeada (Mais Recente -> Menos Recente):\n");
    printf("    HEAD -> ");
    if (cache->head == NULL) {
        printf("(VAZIA)");
    } else {
        Node *curr = cache->head;
        while (curr != NULL) {
            printf("[K:%d | V:%d]", curr->key, curr->value);
            if (curr->next != NULL) {
                printf(" <-> ");
            }
            curr = curr->next;
        }
    }
    printf(" <- TAIL\n");

    /* 2. Visualizacao dos Baldes da Tabela Hash */
    printf("\n[2] Tabela Hash (Baldes / Buckets = %d):\n", cache->num_buckets);
    for (int i = 0; i < cache->num_buckets; i++) {
        printf("    Bucket[%2d]: ", i);
        Node *curr = cache->buckets[i];
        if (curr == NULL) {
            printf("NULL");
        } else {
            while (curr != NULL) {
                printf("[K:%d | V:%d]", curr->key, curr->value);
                if (curr->hash_next != NULL) {
                    printf(" -> ");
                }
                curr = curr->hash_next;
            }
            printf(" -> NULL");
        }
        printf("\n");
    }
    printf("============================================================\n");
}

/* =========================================================================
 * PERSISTENCIA EM ARQUIVO BINARIO (.bin)
 * ========================================================================= */

int lru_save_binary(LRUCache *cache, const char *filename) {
    if (cache == NULL) {
        return 0;
    }

    FILE *fp = fopen(filename, "wb");
    if (fp == NULL) {
        return 0;
    }

    fwrite(&cache->capacity, sizeof(int), 1, fp);
    fwrite(&cache->size, sizeof(int), 1, fp);

    /* Salva da cauda para a cabeca para preservar a ordem de recencia ao recarregar */
    Node *curr = cache->tail;
    while (curr != NULL) {
        fwrite(&curr->key, sizeof(int), 1, fp);
        fwrite(&curr->value, sizeof(int), 1, fp);
        curr = curr->prev;
    }

    fclose(fp);
    return 1;
}

LRUCache* lru_load_binary(const char *filename) {
    FILE *fp = fopen(filename, "rb");
    if (fp == NULL) {
        return NULL;
    }

    int capacity = 0;
    int size = 0;
    if (fread(&capacity, sizeof(int), 1, fp) != 1 ||
        fread(&size, sizeof(int), 1, fp) != 1 ||
        capacity <= 0 || size < 0 || size > capacity) {
        fclose(fp);
        return NULL;
    }

    LRUCache *cache = lru_create(capacity);
    if (cache == NULL) {
        fclose(fp);
        return NULL;
    }

    for (int i = 0; i < size; i++) {
        int key = 0, value = 0;
        if (fread(&key, sizeof(int), 1, fp) != 1 ||
            fread(&value, sizeof(int), 1, fp) != 1) {
            lru_free(cache);
            fclose(fp);
            return NULL;
        }
        Node *new_node = (Node*) malloc(sizeof(Node));
        if (new_node == NULL) {
            lru_free(cache);
            fclose(fp);
            return NULL;
        }
        new_node->key = key;
        new_node->value = value;
        new_node->prev = NULL;
        new_node->next = NULL;
        new_node->hash_next = NULL;
        list_insert_head(cache, new_node);
        hash_insert(cache, new_node);
        cache->size++;
    }

    fclose(fp);
    return cache;
}

/* =========================================================================
 * FUNCOES DE LEITURA SEGURA E CASOS DE TESTE OBRIGATORIOS
 * ========================================================================= */

static int read_int(const char *prompt) {
    char buffer[128];
    int val = 0;

    while (1) {
        printf("%s", prompt);
        fflush(stdout);
        if (fgets(buffer, sizeof(buffer), stdin) == NULL) {
            return 0;
        }
        if (sscanf(buffer, "%d", &val) == 1) {
            return val;
        }
        printf("[ERRO] Entrada invalida. Digite um numero inteiro.\n");
    }
}

static void run_mandatory_tests(void) {
    printf("\n############################################################\n");
    printf(" EXECUTANDO OS 3 CASOS DE TESTE OBRIGATORIOS\n");
    printf("############################################################\n");

    /* TESTE 1: Estouro de Capacidade (Eviccao) */
    printf("\n--- TESTE 1: Estouro de Capacidade (Capacidade N = 3) ---\n");
    LRUCache *t1 = lru_create(3);
    lru_put(t1, 1, 100);
    lru_put(t1, 2, 200);
    lru_put(t1, 3, 300);
    lru_print_cache(t1);
    printf(">> Inserindo 4o elemento (chave 4, valor 400) para forcar eviccao da cauda (chave 1):\n");
    lru_put(t1, 4, 400);
    lru_print_cache(t1);
    int res1 = lru_get(t1, 1);
    printf(">> Verificacao get(1) apos eviccao: %d (Esperado: -1) -> %s\n",
           res1, (res1 == -1) ? "APROVADO" : "REPROVADO");
    lru_free(t1);

    /* TESTE 2: Atualizacao de Recencia (Promotion) */
    printf("\n--- TESTE 2: Atualizacao de Recencia / Promocao (Capacidade N = 3) ---\n");
    LRUCache *t2 = lru_create(3);
    printf(">> Inserindo A(1=10), B(2=20), C(3=30):\n");
    lru_put(t2, 1, 10);
    lru_put(t2, 2, 20);
    lru_put(t2, 3, 30);
    lru_print_cache(t2);
    printf(">> Acessando A via get(1) para promove-lo a cabeca:\n");
    int valA = lru_get(t2, 1);
    printf(">> Resultado get(1) = %d\n", valA);
    lru_print_cache(t2);
    printf(">> Inserindo D(4=40). Alvo esperado da eviccao: B(chave 2):\n");
    lru_put(t2, 4, 40);
    lru_print_cache(t2);
    int resB = lru_get(t2, 2);
    printf(">> Verificacao get(2) apos eviccao: %d (Esperado: -1) -> %s\n",
           resB, (resB == -1) ? "APROVADO" : "REPROVADO");
    lru_free(t2);

    /* TESTE 3: Atualizacao de Valor */
    printf("\n--- TESTE 3: Atualizacao de Valor (X=10 -> X=20) ---\n");
    LRUCache *t3 = lru_create(3);
    lru_put(t3, 50, 10);
    int size_before = t3->size;
    lru_put(t3, 50, 20);
    int size_after = t3->size;
    int valX = lru_get(t3, 50);
    lru_print_cache(t3);
    printf(">> Tamanho antes: %d | Tamanho depois: %d | get(50): %d\n",
           size_before, size_after, valX);
    printf(">> Resultado: %s\n",
           (size_before == size_after && valX == 20) ? "APROVADO" : "REPROVADO");
    lru_free(t3);

    printf("\n############################################################\n");
    printf(" FIM DOS CASOS DE TESTE OBRIGATORIOS\n");
    printf("############################################################\n");
}

/* =========================================================================
 * MENU INTERATIVO PRINCIPAL
 * ========================================================================= */

int main(void) {
    LRUCache *cache = NULL;
    int option = -1;

    printf("============================================================\n");
    printf("       SIMULADOR DE CACHE LRU (Least Recently Used)\n");
    printf("     Tabela Hash + Lista Duplamente Encadeada - O(1)\n");
    printf("============================================================\n");

    int cap = 0;
    while (cap <= 0) {
        cap = read_int("Informe a capacidade inicial da Cache (inteiro > 0): ");
        if (cap <= 0) {
            printf("[AVISO] A capacidade deve ser maior que zero.\n");
        }
    }

    cache = lru_create(cap);
    if (cache == NULL) {
        printf("[ERRO FATAL] Nao foi possivel criar a cache.\n");
        return 1;
    }
    printf("[OK] Cache LRU criada com capacidade para %d elemento(s).\n", cap);

    while (option != 0) {
        printf("\n----------------------- MENU PRINCIPAL ---------------------\n");
        printf(" [1] Inserir / Atualizar elemento (PUT)\n");
        printf(" [2] Consultar elemento por chave (GET)\n");
        printf(" [3] Visualizar estado da Cache (Lista + Tabela Hash)\n");
        printf(" [4] Redefinir capacidade (Nova Cache)\n");
        printf(" [5] Executar os 3 Casos de Teste Obrigatorios\n");
        printf(" [6] Salvar estado da Cache em arquivo binario (cache.bin)\n");
        printf(" [7] Carregar estado da Cache de arquivo binario (cache.bin)\n");
        printf(" [0] Sair\n");
        printf("------------------------------------------------------------\n");

        option = read_int("Escolha uma opcao: ");

        switch (option) {
            case 1: {
                int key = read_int("  -> Digite a CHAVE (numero inteiro): ");
                int value = read_int("  -> Digite o VALOR (numero inteiro): ");
                lru_put(cache, key, value);
                lru_print_cache(cache);
                break;
            }
            case 2: {
                int key = read_int("  -> Digite a CHAVE para consulta: ");
                int result = lru_get(cache, key);
                if (result == -1) {
                    printf("[CACHE MISS] Chave %d nao encontrada (retorno: -1).\n", key);
                } else {
                    printf("[CACHE HIT] Chave %d encontrada! Valor = %d (promovida para o inicio).\n",
                           key, result);
                }
                lru_print_cache(cache);
                break;
            }
            case 3: {
                lru_print_cache(cache);
                break;
            }
            case 4: {
                int new_cap = read_int("  -> Informe a nova capacidade (inteiro > 0): ");
                if (new_cap <= 0) {
                    printf("[AVISO] Capacidade invalida. Mantendo cache atual.\n");
                } else {
                    lru_free(cache);
                    cache = lru_create(new_cap);
                    printf("[OK] Nova cache criada com capacidade para %d elemento(s).\n", new_cap);
                }
                break;
            }
            case 5: {
                run_mandatory_tests();
                break;
            }
            case 6: {
                if (lru_save_binary(cache, "cache.bin")) {
                    printf("[OK] Estado da cache salvo com sucesso em 'cache.bin'.\n");
                } else {
                    printf("[ERRO] Nao foi possivel salvar 'cache.bin'.\n");
                }
                break;
            }
            case 7: {
                LRUCache *loaded = lru_load_binary("cache.bin");
                if (loaded != NULL) {
                    lru_free(cache);
                    cache = loaded;
                    printf("[OK] Cache carregada de 'cache.bin' (Ocupacao: %d/%d).\n",
                           cache->size, cache->capacity);
                    lru_print_cache(cache);
                } else {
                    printf("[ERRO] Nao foi possivel carregar 'cache.bin' (arquivo inexistente ou invalido).\n");
                }
                break;
            }
            case 0: {
                printf("Encerrando o simulador e liberando memoria...\n");
                break;
            }
            default: {
                printf("[AVISO] Opcao invalida. Tente novamente.\n");
                break;
            }
        }
    }

    lru_free(cache);
    printf("Memoria liberada. Programa encerrado.\n");
    return 0;
}
