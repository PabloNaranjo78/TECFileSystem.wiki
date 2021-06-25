## Lista enlazada con anidación

Una lista enlazada simple consiste en una estructura compuesta de nodos que funcionan con base en referencias hacia los nodos siguientes, manteniendo la referencia a un nodo "head". Estos nodos funcionan con la particularidad de que anidan otra estructura (de la cuál hablaremos más adelante). La lista en este caso es propuesta dentro de un contexto específico, con un nodo dedicado a la solución del problema (siendo representaciones de caracteres). Esto se logra por medio de la programación de operaciones únicas para el caso de Huffman Code (contexto de solución). La lista se ordena constantemente para  poder aplicar dicho algoritmo.




    class CharacterList {
    public:
        CharacterList();
        void addCharacters(string newCharacters);
        void printList();
        bool checkSort();
        void printTree();
        void deleteNode(string character);
        void deleteFirstNode();
        void addNode(CharacterListNode* newNode);
        CharacterListNode* getList();
        CharacterListNode* getNode();
    private:
        CharacterListNode* ListNode = nullptr;
        void sortList();
    };


## Árbol binario

Para complementar las funcionalidades de Huffman Code en el contexto de una lista es necesario añadir la posibilidad de que cada nodo pueda tener dos nodos hijos. Esta estructura puede entenderse como un árbol binario anidado, cuyos nodos (derecho e izquierdo) permiten almacenar datos con cierta jerarquía, permitiendo así generar los códigos para Huffman Code.

