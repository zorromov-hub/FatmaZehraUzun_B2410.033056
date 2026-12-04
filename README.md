# FatmaZehraUzun_B2410.033056
Data Structure Homework

#include <stdio.h>
#include <stdlib.h>

/* ---------------- LINKED LIST ---------------- */
typedef struct Node {
    int data;
    struct Node *next;
} Node;

Node* add_list(Node *head, int value) {
    Node *new_node = (Node *)malloc(sizeof(Node));
    new_node->data = value;
    new_node->next = NULL;

    if (head == NULL) {
        return new_node;
    }

    Node *curr = head;
    while (curr->next != NULL) {
        curr = curr->next;
    }
    curr->next = new_node;
    return head;
}

Node* remove_list(Node *head, int value) {
    if (head == NULL) {
        return NULL;
    }

    if (head->data == value) {
        return head->next;
    }

    Node *curr = head;
    while (curr->next != NULL && curr->next->data != value) {
        curr = curr->next;
    }

    if (curr->next != NULL) {
        curr->next = curr->next->next;
    }
    return head;
}

int search_list(Node *head, int value) {
    Node *curr = head;
    while (curr != NULL) {
        if (curr->data == value) {
            return 1;
        }
        curr = curr->next;
    }
    return 0;
}

void print_list(Node *head) {
    Node *curr = head;
    while (curr != NULL) {
        printf("%d -> ", curr->data);
        curr = curr->next;
    }
    printf("NULL\n");
}

/* ---------------- BINARY SEARCH TREE ---------------- */
typedef struct TreeNode {
    int data;
    struct TreeNode *left;
    struct TreeNode *right;
} TreeNode;

TreeNode* add_tree(TreeNode *root, int value) {
    if (root == NULL) {
        TreeNode *new_node = (TreeNode *)malloc(sizeof(TreeNode));
        new_node->data = value;
        new_node->left = NULL;
        new_node->right = NULL;
        return new_node;
    }

    if (value < root->data) {
        root->left = add_tree(root->left, value);
    } else if (value > root->data) {
        root->right = add_tree(root->right, value);
    }
    return root;
}

TreeNode* find_min(TreeNode *node) {
    while (node != NULL && node->left != NULL) {
        node = node->left;
    }
    return node;
}

TreeNode* remove_tree(TreeNode *root, int value) {
    if (root == NULL) {
        return NULL;
    }

    if (value < root->data) {
        root->left = remove_tree(root->left, value);
    } else if (value > root->data) {
        root->right = remove_tree(root->right, value);
    } else {
        if (root->left == NULL) {
            return root->right;
        }
        if (root->right == NULL) {
            return root->left;
        }
        TreeNode *min_node = find_min(root->right);
        root->data = min_node->data;
        root->right = remove_tree(root->right, min_node->data);
    }
    return root;
}

int search_tree(TreeNode *root, int value) {
    TreeNode *curr = root;
    while (curr != NULL) {
        if (value == curr->data) {
            return 1;
        } else if (value < curr->data) {
            curr = curr->left;
        } else {
            curr = curr->right;
        }
    }
    return 0;
}

void print_inorder(TreeNode *root) {
    if (root == NULL) {
        return;
    }
    print_inorder(root->left);
    printf("%d ", root->data);
    print_inorder(root->right);
}

/* ---------------- MAIN PROGRAM ---------------- */
int main(void) {
    int nums[] = {50, 30, 70, 20, 40, 60, 80};
    int count = 7;

    Node *list = NULL;
    TreeNode *tree = NULL;

    /* ADD */
    printf("--- ADD OPERATION ---\n");
    for (int i = 0; i < count; i++) {
        list = add_list(list, nums[i]);
        tree = add_tree(tree, nums[i]);
    }
    printf("Linked List: ");
    print_list(list);
    printf("BST (Inorder): ");
    print_inorder(tree);
    printf("\n\n");

    /* SEARCH */
    printf("--- SEARCH OPERATION ---\n");
    int targets[] = {40, 99};
    for (int i = 0; i < 2; i++) {
        int t = targets[i];
        printf("Searching for %d -> Linked List: %s, BST: %s\n",
               t,
               search_list(list, t) ? "Found" : "Not Found",
               search_tree(tree, t) ? "Found" : "Not Found");
    }
    printf("\n");

    /* REMOVE */
    printf("--- REMOVE OPERATION ---\n");
    int to_delete[] = {20, 30};
    for (int i = 0; i < 2; i++) {
        int d = to_delete[i];
        list = remove_list(list, d);
        tree = remove_tree(tree, d);
        printf("After removing %d:\n", d);
        printf("  Linked List: ");
        print_list(list);
        printf("  BST (Inorder): ");
        print_inorder(tree);
        printf("\n");
    }

    return 0;
}
