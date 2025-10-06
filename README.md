#include <iostream>
#include <vector>
#include <queue>
#include <map>
#include <string>
#include <functional>

using namespace std;

struct Node {
    char data;
    int frequency;
    Node *left, *right;

    // A constructor to easily create a new node.
    Node(char d, int f) {
        data = d;
        frequency = f;
        left = right = nullptr;
    }
};

// This custom comparator is essential for the priority queue.
// It tells the priority queue to treat the node with the smallest
// frequency as the highest priority, creating a min-heap.
struct CompareNodes {
    bool operator()(Node* a, Node* b) {
        return a->frequency > b->frequency;
    }
};

void generateCodes(Node* root, string currentCode, map<char, string>& huffmanCodes) {
    // If we've reached an empty node, stop.
    if (root == nullptr) {
        return;
    }

    if (root->left == nullptr && root->right == nullptr) {
        huffmanCodes[root->data] = currentCode;
        return;
    }

    // Move to the left child and add '0' to our code.
    generateCodes(root->left, currentCode + "0", huffmanCodes);

    // Then, move to the right child and add '1' to our code.
    generateCodes(root->right, currentCode + "1", huffmanCodes);
}

void buildAndPrintHuffmanCodes(const vector<char>& S, const vector<int>& f) {
    
    priority_queue<Node*, vector<Node*>, CompareNodes> minHeap;

    // Step 1: Create a leaf node for each character and push it into the heap.
    for (size_t i = 0; i < S.size(); ++i) {
        minHeap.push(new Node(S[i], f[i]));
    }

    // Step 2: Build the tree. We continue this process until only one node remains.
    while (minHeap.size() > 1) {
        
        Node* leftChild = minHeap.top();
        minHeap.pop();
        Node* rightChild = minHeap.top();
        minHeap.pop();

        Node* parentNode = new Node('$', leftChild->frequency + rightChild->frequency);
        parentNode->left = leftChild;
        parentNode->right = rightChild;

        // Add the new parent node back into the heap.
        minHeap.push(parentNode);
    }

    // The single remaining node is the root of our completed Huffman tree.
    Node* root = minHeap.top();

    // A map to store our final character-to-code mappings.
    map<char, string> huffmanCodes;

    // Step 3: Generate the codes by traversing the tree.
    generateCodes(root, "", huffmanCodes);

    // Print the Huffman codes.
    cout << "Huffman codes:" << endl;
    for (const auto& pair : huffmanCodes) {
        cout << "  " << pair.first << " : " << pair.second << endl;
    }

    cout << "\nPreorder traversal of codes:" << endl;
    for (const auto& pair : huffmanCodes) {
        cout << "  " << pair.second;
    }
    cout << endl;

    function<void(Node*)> deleteTree = [&](Node* node) {
        if (!node) return;
        deleteTree(node->left);
        deleteTree(node->right);
        delete node;
    };
    deleteTree(root);
}

int main() {
    vector<char> S = {'a', 'b', 'c', 'd', 'e', 'f'};
    vector<int> f = {5, 9, 12, 13, 16, 45};

    buildAndPrintHuffmanCodes(S, f);

    return 0;
}
