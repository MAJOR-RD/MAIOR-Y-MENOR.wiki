/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package maior;

import java.util.Scanner;

/**
 *
 * @author Aluno
 */
public class maiorymenor {
    public static void main(String[] args) {
        Scanner ler =  new Scanner(System.in);

        System.out.println("Digite valor 1: ");
        double n1 = ler.nextDouble();
        System.out.println("Digite valor 2: ");
        double n2 = ler.nextDouble();
        System.out.println("Digite valor 3: ");
        double n3 = ler.nextDouble();

        double maior;
        double menor;
        double igual;
        
        //MAIOR
        if (n1>n2 && n2>n3){
            maior = n1;
            menor = n3; 
        System.out.println("O maior número é: " +maior);
        System.out.println("O menor número é" +menor);
        }
        else if (n2>n1 && n1>n3){
            maior = n2;
            menor = n3;
        System.out.println("O maior número é: " +maior);
        System.out.println("O menor número é" +menor);
        }
        
        else if (n2>n3 && n3>n1){
            maior = n2;
            menor = n1;
        System.out.println("O maior número é: " +maior);
        System.out.println("O menor número é" +menor);
        }
         else if (n3>n2 && n2>n1){
            maior = n3;
            menor = n1;
        System.out.println("O maior número é: " +maior);
        System.out.println("O menor número é" +menor);
        }
         else if (n1>n3 && n3>n2){
            maior = n1;
            menor = n2;
        System.out.println("O maior número é: " +maior);
        System.out.println("O menor número é" +menor);
        }
         else if (n1>n3 && n3>n2){
            maior = n3;
            menor = n2;
        System.out.println("O maior número é: " +maior);
        System.out.println("O menor número é" +menor);
        }
        
        // IGUAIS
         else if (n1==n2 && n2>n3 && n1>n3){
             menor= n3;
             System.out.println("Valor 1 e Valor 2 são iguais e "+menor+" é menor");
            }
         else if (n3==n1 && n1>n2 && n3>n2){
             menor= n2;
             System.out.println("Valor 1 e Valor 3 são iguais e "+menor+" é menor");
            }
         else if (n2==n3 && n2>n1 && n3>n1){
             menor=n1;
             System.out.println("Valor 2 e Valor 3 são iguais e "+menor+" é menor");
            }
         else if (n1==n2 && n2==n3){
             System.out.println("Todos valores são iguais");
         }
        // iguais menores
        else if (n1==n2 && n2<n3 && n1<n3){
            maior= n3;
            System.out.println("Valor 1 e Valor 2 são iguais e "+maior+" é maior");
            }
        else if (n3==n1 && n1<n2 && n3<n2){
            maior= n2;
            System.out.println("Valor 3 e Valor 2 são iguais e "+maior+" é maior");
            }
        else if (n2==n3 && n2<n1 && n3<n1){
            maior= n1;
            System.out.println("Valor 2 e Valor 3 são iguais e "+maior+" é maior");
            }
        
        ler.close();
    }
    
}
