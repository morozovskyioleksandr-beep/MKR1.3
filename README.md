public class Main {
    public static void main(String[] args) {
        // Створюємо початкове повідомлення з зайвими пробілами
        Message msg = new SimpleMessage("Привіт,   це тестове   повідомлення!  ");
        System.out.println("1. Оригінал: " + msg.getContent());

        // Крок 1: Стиснення (видалення пробілів)
  msg = new CompressionDecorator(msg);
        System.out.println("2. Після стиснення: " + msg.getContent());

        // Крок 2: Шифрування
  msg = new EncryptionDecorator(msg);
        System.out.println("3. Після шифрування: " + msg.getContent());

        // Крок 3: Додавання дати
  msg = new TimestampDecorator(msg);
        System.out.println("4. З датою: " + msg.getContent());

        // Крок 4: Додавання автора
  msg = new AuthorDecorator(msg);
        System.out.println("5. Фінальний результат: " + msg.getContent());
    }
}
