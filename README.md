import java.util.Locale;
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
    
        Locale.setDefault(Locale.US);
        Scanner sc = new Scanner(System.in);
        
        String nome;
        char sexo, resp;
        int idade;
        double altura, peso;
        
        do{
            System.out.print("Digite seu nome: ");
            nome = sc.nextLine();
            System.out.print("Digite seu sexo: ");
            sexo = sc.next().charAt(0);
            System.out.print("Digite sua idade: ");
            idade = sc.nextInt();
            System.out.print("Digite sua altura: ");
            altura = sc.nextDouble();
            System.out.print("Digite seu peso: ");
            peso = sc.nextDouble();
            System.out.println("");
            System.out.print("Deseja repetir(S/N): ");
            resp = sc.next().charAt(0);
            System.out.println("");
            sc.nextLine();
        }while(resp == 's' || resp == 'S');
        
        System.out.println("Nome: " + nome);
        System.out.println("Sexo: " + sexo);
        System.out.println("Idade: " + idade);
        System.out.println("Altura: " + String.format("%.2f", altura));
        System.out.println("Peso: " + String.format("%.2f", peso));
        
        System.out.println("");
        
        System.out.println("PROGRAMA FINALIZADO!!");
        
        sc.close();
    }
}
