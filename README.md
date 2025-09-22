# Semana-13

using System;

namespace ArbolBinarioEjemplo
{
    // Clase Nodo
    class Nodo
    {
        public int Valor;
        public Nodo Izquierda, Derecha;

        public Nodo(int valor)
        {
            Valor = valor;
            Izquierda = null;
            Derecha = null;
        }
    }

    // Clase Árbol Binario
    class ArbolBinario
    {
        public Nodo Raiz;

        public void Insertar(int valor)
        {
            Raiz = InsertarRecursivo(Raiz, valor);
        }

        private Nodo InsertarRecursivo(Nodo nodo, int valor)
        {
            if (nodo == null) return new Nodo(valor);

            if (valor < nodo.Valor)
                nodo.Izquierda = InsertarRecursivo(nodo.Izquierda, valor);
            else if (valor > nodo.Valor)
                nodo.Derecha = InsertarRecursivo(nodo.Derecha, valor);

            return nodo;
        }

        public void Inorden() => InordenRecursivo(Raiz);
        private void InordenRecursivo(Nodo nodo)
        {
            if (nodo != null)
            {
                InordenRecursivo(nodo.Izquierda);
                Console.Write(nodo.Valor + " ");
                InordenRecursivo(nodo.Derecha);
            }
        }

        public void Preorden() => PreordenRecursivo(Raiz);
        private void PreordenRecursivo(Nodo nodo)
        {
            if (nodo != null)
            {
                Console.Write(nodo.Valor + " ");
                PreordenRecursivo(nodo.Izquierda);
                PreordenRecursivo(nodo.Derecha);
            }
        }

        public void Postorden() => PostordenRecursivo(Raiz);
        private void PostordenRecursivo(Nodo nodo)
        {
            if (nodo != null)
            {
                PostordenRecursivo(nodo.Izquierda);
                PostordenRecursivo(nodo.Derecha);
                Console.Write(nodo.Valor + " ");
            }
        }

        public bool Buscar(int valor) => BuscarRecursivo(Raiz, valor);

        private bool BuscarRecursivo(Nodo nodo, int valor)
        {
            if (nodo == null) return false;
            if (valor == nodo.Valor) return true;

            return valor < nodo.Valor
                ? BuscarRecursivo(nodo.Izquierda, valor)
                : BuscarRecursivo(nodo.Derecha, valor);
        }

        public void Eliminar(int valor)
        {
            Raiz = EliminarRecursivo(Raiz, valor);
        }

        private Nodo EliminarRecursivo(Nodo nodo, int valor)
        {
            if (nodo == null) return null;

            if (valor < nodo.Valor)
                nodo.Izquierda = EliminarRecursivo(nodo.Izquierda, valor);
            else if (valor > nodo.Valor)
                nodo.Derecha = EliminarRecursivo(nodo.Derecha, valor);
            else
            {
                if (nodo.Izquierda == null) return nodo.Derecha;
                if (nodo.Derecha == null) return nodo.Izquierda;

                Nodo sucesor = EncontrarMinimo(nodo.Derecha);
                nodo.Valor = sucesor.Valor;
                nodo.Derecha = EliminarRecursivo(nodo.Derecha, sucesor.Valor);
            }

            return nodo;
        }

        private Nodo EncontrarMinimo(Nodo nodo)
        {
            while (nodo.Izquierda != null)
                nodo = nodo.Izquierda;
            return nodo;
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            ArbolBinario arbol = new ArbolBinario();
            int opcion;

            do
            {
                Console.WriteLine("\n--- MENÚ ÁRBOL BINARIO ---");
                Console.WriteLine("1. Insertar nodo");
                Console.WriteLine("2. Recorrido inorden");
                Console.WriteLine("3. Recorrido preorden");
                Console.WriteLine("4. Recorrido postorden");
                Console.WriteLine("5. Buscar elemento");
                Console.WriteLine("6. Eliminar nodo");
                Console.WriteLine("0. Salir");
                Console.Write("Seleccione una opción: ");
                opcion = int.Parse(Console.ReadLine());

                switch (opcion)
                {
                    case 1:
                        Console.Write("Ingrese valor a insertar: ");
                        int val = int.Parse(Console.ReadLine());
                        arbol.Insertar(val);
                        break;

                    case 2:
                        Console.WriteLine("Recorrido inorden:");
                        arbol.Inorden();
                        break;

                    case 3:
                        Console.WriteLine("Recorrido preorden:");
                        arbol.Preorden();
                        break;

                    case 4:
                        Console.WriteLine("Recorrido postorden:");
                        arbol.Postorden();
                        break;

                    case 5:
                        Console.Write("Ingrese valor a buscar: ");
                        int buscar = int.Parse(Console.ReadLine());
                        bool encontrado = arbol.Buscar(buscar);
                        Console.WriteLine(encontrado ? "Elemento encontrado." : "No encontrado.");
                        break;

                    case 6:
                        Console.Write("Ingrese valor a eliminar: ");
                        int eliminar = int.Parse(Console.ReadLine());
                        arbol.Eliminar(eliminar);
                        Console.WriteLine("Nodo eliminado (si existía).");
                        break;

                    case 0:
                        Console.WriteLine("Saliendo...");
                        break;

                    default:
                        Console.WriteLine("Opción inválida.");
                        break;
                }

            } while (opcion != 0);
        }
    }
}
