## Conversión de binario a string

Este algoritmo corresponde al tratamiento de cadenas de binarios por medio la conversión utilizando potencias de base dos. Este proceso es bilateral, lo que implica que es necesario una representación abstracta de los bits, los cuales en este caso se implementan con un arreglo de enteros. Estas conversiones generan el material que se guardaría en el RAID, a partir del cual se generaría la paridad que permite la tolerancia a fallos.

    string Converter::convertToBin(string input) {
    
        string s(input);
        char p[s.length()];
        for (int i = 0; i < sizeof(p); i++) {
            p[i] = s[i];
            cout << p[i] << " ";
        }
        cout << endl;
        int inArray[sizeof(p)];
        for (int i=0; i < sizeof(p); i++){
            inArray[i] = p[i];
            cout << inArray[i] << " ";
        }
        cout << endl;
        string result = "";
        for (int i=0; i< s.length(); i++){
            result += this->convertInt(inArray[i]);
        }
        cout << "Resultado: " << result << endl;
        return result;
    
    }

## Bubble Sort

Este algoritmo reordena los elementos de una lista del menor al mayor, para esto evalúa el valor de un elemento y lo compara con el siguiente, en caso de que el primer elemento debe compararse con todos para hallar una posición preliminar, siendo esto un ciclo que se cumple para todos los elementos de forma cíclica. 

## Huffman Code

