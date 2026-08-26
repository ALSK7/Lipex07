package com.mycompany.zero2;
import java.util.Scanner;

public class Ex07 {
     public static void main(String[] args) {

        Scanner entrada = new Scanner(System.in);

        System.out.print("Digite a area a ser pintada (m2): ");
        double area = entrada.nextDouble();

        double litrosNecessarios = (area / 6.0) * 1.10;

        System.out.printf("\nLitros necessarios (com 10%% de folga): %.2f L%n",
                litrosNecessarios);

        int latas18 = (int) Math.ceil(litrosNecessarios / 18.0);
        double preco18 = latas18 * 80.0;

        System.out.println("\n--- Somente latas de 18 litros ---");
        System.out.println("Quantidade: " + latas18 + " lata(s)");
        System.out.printf("Preco: R$ %.2f%n", preco18);

        int galoes4 = (int) Math.ceil(litrosNecessarios / 4.0);
        double preco4 = galoes4 * 25.0;

        System.out.println("\n--- Somente galoes de 4 litros ---");
        System.out.println("Quantidade: " + galoes4 + " galao(oes)");
        System.out.printf("Preco: R$ %.2f%n", preco4);

        
        int melhorLatas18 = 0;
        int melhorGaloes4 = 0;
        double menorPreco = Double.MAX_VALUE;

        int maxLatas18 = (int) Math.ceil(litrosNecessarios / 18.0);

        for (int i = 0; i <= maxLatas18; i++) {

            double litrosRestantes = litrosNecessarios - (i * 18.0);

            int quantidadeGaloes;

            if (litrosRestantes > 0) {
                quantidadeGaloes = (int) Math.ceil(litrosRestantes / 4.0);
            } else {
                quantidadeGaloes = 0;
            }

            double precoTotal = (i * 80.0) + (quantidadeGaloes * 25.0);

            if (precoTotal < menorPreco) {
                menorPreco = precoTotal;
                melhorLatas18 = i;
                melhorGaloes4 = quantidadeGaloes;
            }
        }

        System.out.println("\n--- Mistura pelo menor preco ---");
        System.out.println("Latas de 18 litros: " + melhorLatas18);
        System.out.println("Galoes de 4 litros: " + melhorGaloes4);
        System.out.printf("Preco: R$ %.2f%n", menorPreco);

        entrada.close();
    }
}
