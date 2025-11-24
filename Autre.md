using System;
using System.Collections.Generic;
using System.Linq;

namespace EcommerceSystem
{
    // Exceptions personnalisées
    public class InsufficientStockException : Exception
    {
        public InsufficientStockException(string message) : base(message) { }
    }

    public class ProductNotFoundException : Exception
    {
        public ProductNotFoundException(string message) : base(message) { }
    }

    // Interface pour les stratégies de réduction
    public interface IDiscountable
    {
        decimal ApplyDiscount(decimal originalPrice);
        string GetDiscountDescription();
    }

    // Enum pour le statut de commande
    public enum OrderStatus
    {
        Pending,
        Processing,
        Shipped,
        Delivered,
        Cancelled
    }

    // Classe Product
    public class Product
    {
        public string Id { get; set; }
        public string Name { get; set; }
        public decimal Price { get; set; }
        public int Stock { get; set; }
        public string Category { get; set; }

        public bool IsInStock()
        {
            return Stock > 0;
        }

        public override string ToString()
        {
            return $"{Name} ({Category}) - {Price:C} - Stock: {Stock}";
        }
    }

    // Classe OrderItem (ligne de commande)
    public class OrderItem
    {
        public Product Product { get; set; }
        public int Quantity { get; set; }

        // Propriété calculée
        public decimal Subtotal
        {
            get { return Product.Price * Quantity; }
        }

        public override string ToString()
        {
            return $"{Product.Name} × {Quantity} = {Subtotal:C}";
        }
    }

    // Classe Order
    public class Order
    {
        private List<OrderItem> items;

        public string OrderId { get; set; }
        public string CustomerName { get; set; }
        public DateTime OrderDate { get; set; }
        public OrderStatus Status { get; set; }
        public IDiscountable DiscountStrategy { get; set; }

        public Order(string orderId, string customerName)
        {
            OrderId = orderId;
            CustomerName = customerName;
            OrderDate = DateTime.Now;
            Status = OrderStatus.Pending;
            items = new List<OrderItem>();
        }

        // Ajouter un item à la commande
        public void AddItem(Product product, int quantity)
        {
            if (!product.IsInStock())
            {
                throw new InsufficientStockException($"Le produit '{product.Name}' n'est pas en stock");
            }

            if (product.Stock < quantity)
            {
                throw new InsufficientStockException(
                    $"Stock insuffisant pour '{product.Name}'. Disponible: {product.Stock}, demandé: {quantity}");
            }

            // Décrémenter le stock
            product.Stock -= quantity;

            // Vérifier si le produit existe déjà dans la commande
            var existingItem = items.FirstOrDefault(i => i.Product.Id == product.Id);
            if (existingItem != null)
            {
                existingItem.Quantity += quantity;
            }
            else
            {
                items.Add(new OrderItem { Product = product, Quantity = quantity });
            }

            Console.WriteLine($"✓ {quantity}× {product.Name} ajouté à la commande {OrderId}");
        }

        // Retirer un item
        public void RemoveItem(string productId)
        {
            var item = items.FirstOrDefault(i => i.Product.Id == productId);
            if (item != null)
            {
                // Remettre le stock
                item.Product.Stock += item.Quantity;
                items.Remove(item);
                Console.WriteLine($"✓ {item.Product.Name} retiré de la commande");
            }
        }

        // Total avant réduction
        public decimal TotalBeforeDiscount
        {
            get { return items.Sum(i => i.Subtotal); }
        }

        // Total après réduction
        public decimal TotalAfterDiscount
        {
            get
            {
                if (DiscountStrategy != null)
                {
                    return DiscountStrategy.ApplyDiscount(TotalBeforeDiscount);
                }
                return TotalBeforeDiscount;
            }
        }

        // Économie réalisée
        public decimal SavingsAmount
        {
            get { return TotalBeforeDiscount - TotalAfterDiscount; }
        }

        // Mettre à jour le statut
        public void UpdateStatus(OrderStatus newStatus)
        {
            Status = newStatus;
            Console.WriteLine($"✓ Commande {OrderId} : statut changé vers {Status}");
        }

        // Obtenir tous les items
        public List<OrderItem> GetItems()
        {
            return new List<OrderItem>(items); // Retourne une copie
        }

        public override string ToString()
        {
            var discount = DiscountStrategy != null ? $" ({DiscountStrategy.GetDiscountDescription()})" : "";
            return $"Commande {OrderId} - {CustomerName} - {OrderDate:dd/MM/yyyy} - " +
                   $"Statut: {Status} - Total: {TotalAfterDiscount:C}{discount}";
        }
    }

    // Stratégie 1 : Réduction en pourcentage
    public class PercentageDiscount : IDiscountable
    {
        public decimal Percentage { get; set; }

        public PercentageDiscount(decimal percentage)
        {
            Percentage = percentage;
        }

        public decimal ApplyDiscount(decimal originalPrice)
        {
            return originalPrice * (1 - Percentage / 100);
        }

        public string GetDiscountDescription()
        {
            return $"-{Percentage}%";
        }
    }

    // Stratégie 2 : Réduction montant fixe
    public class FixedAmountDiscount : IDiscountable
    {
        public decimal Amount { get; set; }

        public FixedAmountDiscount(decimal amount)
        {
            Amount = amount;
        }

        public decimal ApplyDiscount(decimal originalPrice)
        {
            var newPrice = originalPrice - Amount;
            return newPrice > 0 ? newPrice : 0; // Ne peut pas être négatif
        }

        public string GetDiscountDescription()
        {
            return $"-{Amount:C}";
        }
    }

    // Stratégie 3 : Achetez X, obtenez Y% de réduction
    public class BuyXGetYDiscount : IDiscountable
    {
        public int MinimumQuantity { get; set; }
        public decimal DiscountPercentage { get; set; }

        public BuyXGetYDiscount(int minimumQuantity, decimal discountPercentage)
        {
            MinimumQuantity = minimumQuantity;
            DiscountPercentage = discountPercentage;
        }

        public decimal ApplyDiscount(decimal originalPrice)
        {
            // Cette stratégie simplifiée applique la réduction si conditions remplies
            // Dans un vrai système, elle devrait vérifier la quantité d'items
            return originalPrice * (1 - DiscountPercentage / 100);
        }

        public string GetDiscountDescription()
        {
            return $"Achetez {MinimumQuantity}+, obtenez {DiscountPercentage}% de réduction";
        }
    }

    // Classe Store
    public class Store
    {
        private List<Product> products;
        private List<Order> orders;
        private int orderCounter;

        public string Name { get; set; }

        public Store(string name)
        {
            Name = name;
            products = new List<Product>();
            orders = new List<Order>();
            orderCounter = 1;
        }

        // Ajouter un produit
        public void AddProduct(Product product)
        {
            products.Add(product);
        }

        // Récupérer un produit par ID
        public Product GetProductById(string id)
        {
            var product = products.FirstOrDefault(p => p.Id == id);
            if (product == null)
            {
                throw new ProductNotFoundException($"Produit avec ID '{id}' introuvable");
            }
            return product;
        }

        // Récupérer des produits par catégorie
        public List<Product> GetProductsByCategory(string category)
        {
            return products.Where(p => p.Category.Equals(category, StringComparison.OrdinalIgnoreCase)).ToList();
        }

        // Produits avec stock faible
        public List<Product> GetLowStockProducts(int threshold)
        {
            return products.Where(p => p.Stock < threshold).ToList();
        }

        // Créer une nouvelle commande
        public Order CreateOrder(string customerName)
        {
            var order = new Order($"ORD-{orderCounter:D4}", customerName);
            orders.Add(order);
            orderCounter++;
            Console.WriteLine($"✓ Commande {order.OrderId} créée pour {customerName}");
            return order;
        }

        // Récupérer les commandes par statut
        public List<Order> GetOrdersByStatus(OrderStatus status)
        {
            return orders.Where(o => o.Status == status).ToList();
        }

        // Calculer le revenu total (commandes livrées uniquement)
        public decimal GetTotalRevenue()
        {
            return orders
                .Where(o => o.Status == OrderStatus.Delivered)
                .Sum(o => o.TotalAfterDiscount);
        }

        // Top produits les plus vendus
        public List<(Product Product, int TotalSold)> GetTopSellingProducts(int count)
        {
            // Récupérer tous les items de toutes les commandes
            var allItems = orders
                .Where(o => o.Status != OrderStatus.Cancelled)
                .SelectMany(o => o.GetItems());

            // Grouper par produit et compter
            var topProducts = allItems
                .GroupBy(item => item.Product.Id)
                .Select(group => (
                    Product: products.First(p => p.Id == group.Key),
                    TotalSold: group.Sum(item => item.Quantity)
                ))
                .OrderByDescending(x => x.TotalSold)
                .Take(count)
                .ToList();

            return topProducts;
        }

        // Commandes d'un client
        public List<Order> GetOrdersByCustomer(string customerName)
        {
            return orders.Where(o => o.CustomerName.Equals(customerName, StringComparison.OrdinalIgnoreCase)).ToList();
        }

        // Afficher tous les produits
        public void DisplayAllProducts()
        {
            Console.WriteLine($"\n=== Catalogue de {Name} ===");
            var groupedByCategory = products.GroupBy(p => p.Category);
            foreach (var categoryGroup in groupedByCategory)
            {
                Console.WriteLine($"\n[{categoryGroup.Key}]");
                foreach (var product in categoryGroup)
                {
                    Console.WriteLine($"  - {product}");
                }
            }
        }

        // Statistiques
        public void DisplayStatistics()
        {
            Console.WriteLine($"\n=== Statistiques de {Name} ===");
            Console.WriteLine($"Nombre de produits: {products.Count}");
            Console.WriteLine($"Nombre de commandes: {orders.Count}");
            Console.WriteLine($"Revenu total (livré): {GetTotalRevenue():C}");
            Console.WriteLine($"Commandes en attente: {GetOrdersByStatus(OrderStatus.Pending).Count}");
            Console.WriteLine($"Commandes livrées: {GetOrdersByStatus(OrderStatus.Delivered).Count}");
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("=== SYSTÈME E-COMMERCE ===\n");

            // Créer un magasin
            var store = new Store("TechStore");

            // Ajouter des produits
            Console.WriteLine("=== Ajout des produits ===");
            store.AddProduct(new Product { Id = "P001", Name = "Laptop Dell", Price = 999m, Stock = 5, Category = "Informatique" });
            store.AddProduct(new Product { Id = "P002", Name = "Clavier mécanique", Price = 89m, Stock = 15, Category = "Accessoires" });
            store.AddProduct(new Product { Id = "P003", Name = "Souris gaming", Price = 49m, Stock = 20, Category = "Accessoires" });
            store.AddProduct(new Product { Id = "P004", Name = "Écran 27 pouces", Price = 299m, Stock = 8, Category = "Informatique" });
            store.AddProduct(new Product { Id = "P005", Name = "Webcam HD", Price = 79m, Stock = 2, Category = "Accessoires" });
            store.AddProduct(new Product { Id = "P006", Name = "Casque audio", Price = 129m, Stock = 12, Category = "Audio" });
            store.AddProduct(new Product { Id = "P007", Name = "Microphone USB", Price = 59m, Stock = 10, Category = "Audio" });
            store.AddProduct(new Product { Id = "P008", Name = "SSD 1TB", Price = 119m, Stock = 25, Category = "Informatique" });
            store.AddProduct(new Product { Id = "P009", Name = "RAM 16GB", Price = 79m, Stock = 18, Category = "Informatique" });
            store.AddProduct(new Product { Id = "P010", Name = "Hub USB-C", Price = 39m, Stock = 30, Category = "Accessoires" });

            // Afficher le catalogue
            store.DisplayAllProducts();

            // Test 1 : Créer des commandes
            Console.WriteLine("\n=== TEST 1: Création de commandes ===");
            try
            {
                var order1 = store.CreateOrder("Alice Dupont");
                order1.AddItem(store.GetProductById("P001"), 1); // Laptop
                order1.AddItem(store.GetProductById("P002"), 2); // Claviers
                order1.AddItem(store.GetProductById("P003"), 2); // Souris
                order1.DiscountStrategy = new PercentageDiscount(10); // 10% de réduction
                order1.UpdateStatus(OrderStatus.Processing);

                Console.WriteLine($"\n{order1}");
                Console.WriteLine($"Détail:");
                foreach (var item in order1.GetItems())
                {
                    Console.WriteLine($"  - {item}");
                }
                Console.WriteLine($"Total avant réduction: {order1.TotalBeforeDiscount:C}");
                Console.WriteLine($"Total après réduction: {order1.TotalAfterDiscount:C}");
                Console.WriteLine($"Économie: {order1.SavingsAmount:C}");
            }
            catch (Exception e)
            {
                Console.WriteLine($"✗ Erreur: {e.Message}");
            }

            // Test 2 : Deuxième commande avec réduction fixe
            Console.WriteLine("\n=== TEST 2: Commande avec réduction fixe ===");
            try
            {
                var order2 = store.CreateOrder("Bob Martin");
                order2.AddItem(store.GetProductById("P004"), 1); // Écran
                order2.AddItem(store.GetProductById("P006"), 1); // Casque
                order2.DiscountStrategy = new FixedAmountDiscount(50); // 50€ de réduction
                order2.UpdateStatus(OrderStatus.Shipped);

                Console.WriteLine($"\n{order2}");
                Console.WriteLine($"Total avant réduction: {order2.TotalBeforeDiscount:C}");
                Console.WriteLine($"Total après réduction: {order2.TotalAfterDiscount:C}");
            }
            catch (Exception e)
            {
                Console.WriteLine($"✗ Erreur: {e.Message}");
            }

            // Test 3 : Troisième commande
            Console.WriteLine("\n=== TEST 3: Commande sans réduction ===");
            try
            {
                var order3 = store.CreateOrder("Charlie Bernard");
                order3.AddItem(store.GetProductById("P008"), 2); // SSD
                order3.AddItem(store.GetProductById("P009"), 2); // RAM
                order3.UpdateStatus(OrderStatus.Delivered); // Livré

                Console.WriteLine($"\n{order3}");
            }
            catch (Exception e)
            {
                Console.WriteLine($"✗ Erreur: {e.Message}");
            }

            // Test 4 : Tester l'exception de stock insuffisant
            Console.WriteLine("\n=== TEST 4: Stock insuffisant ===");
            try
            {
                var order4 = store.CreateOrder("David Leroy");
                order4.AddItem(store.GetProductById("P001"), 10); // Seulement 4 restants!
            }
            catch (InsufficientStockException e)
            {
                Console.WriteLine($"✗ Exception attendue: {e.Message}");
            }

            // Test 5 : Produit introuvable
            Console.WriteLine("\n=== TEST 5: Produit introuvable ===");
            try
            {
                var product = store.GetProductById("P999");
            }
            catch (ProductNotFoundException e)
            {
                Console.WriteLine($"✗ Exception attendue: {e.Message}");
            }

            // Test 6 : Produits par catégorie
            Console.WriteLine("\n=== TEST 6: Produits de la catégorie Informatique ===");
            var infoProducts = store.GetProductsByCategory("Informatique");
            foreach (var product in infoProducts)
            {
                Console.WriteLine($"- {product}");
            }

            // Test 7 : Produits en rupture de stock
            Console.WriteLine("\n=== TEST 7: Produits avec stock < 5 ===");
            var lowStock = store.GetLowStockProducts(5);
            foreach (var product in lowStock)
            {
                Console.WriteLine($"- {product}");
            }

            // Test 8 : Top 3 des produits les plus vendus
            Console.WriteLine("\n=== TEST 8: Top 3 des produits les plus vendus ===");
            var topProducts = store.GetTopSellingProducts(3);
            for (int i = 0; i < topProducts.Count; i++)
            {
                var (product, totalSold) = topProducts[i];
                Console.WriteLine($"{i + 1}. {product.Name} - {totalSold} unités vendues");
            }

            // Test 9 : Commandes par statut
            Console.WriteLine("\n=== TEST 9: Commandes livrées ===");
            var deliveredOrders = store.GetOrdersByStatus(OrderStatus.Delivered);
            foreach (var order in deliveredOrders)
            {
                Console.WriteLine($"- {order}");
            }

            // Test 10 : Commandes d'un client
            Console.WriteLine("\n=== TEST 10: Commandes d'Alice Dupont ===");
            var aliceOrders = store.GetOrdersByCustomer("Alice Dupont");
            foreach (var order in aliceOrders)
            {
                Console.WriteLine($"- {order}");
            }

            // Statistiques finales
            store.DisplayStatistics();

            Console.WriteLine("\n=== FIN DES TESTS ===");
            Console.ReadLine();
        }
    }
}

/*
 * CONCEPTS AVANCÉS DE CET EXERCICE :
 * 
 * 1. PATTERN STRATEGY
 *    - IDiscountable permet de changer la stratégie de réduction dynamiquement
 *    - Principe SOLID : Open/Closed (ouvert à l'extension, fermé à la modification)
 * 
 * 2. ENUM
 *    - OrderStatus définit un ensemble de valeurs possibles
 *    - Plus sûr que des strings pour représenter des états
 * 
 * 3. TUPLES
 *    - (Product Product, int TotalSold) : retour de plusieurs valeurs
 *    - Syntaxe moderne C# 7+
 * 
 * 4. LINQ COMPLEXE
 *    - SelectMany : aplatit les collections (tous les items de toutes les commandes)
 *    - GroupBy : groupe par clé
 *    - Take : prend les N premiers éléments
 * 
 * 5. GESTION D'ÉTAT
 *    - Le stock est décrémenté lors de l'ajout à la commande
 *    - Restauré lors de la suppression
 *    - Gestion cohérente de l'état du système
 * 
 * 6. EXCEPTIONS MULTIPLES
 *    - Différents types d'exceptions pour différents cas d'erreur
 *    - Permet un catch spécifique selon le problème
 * 
 * 7. STRING INTERPOLATION AVANCÉE
 *    - {orderCounter:D4} : formate avec 4 chiffres (0001, 0002...)
 *    - :C : format monétaire
 *    - :dd/MM/yyyy : format de date
 */