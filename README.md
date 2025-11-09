import 'package:flutter/material.dart';

void main() {
  runApp(const CalorieTrackerApp());
}

class CalorieTrackerApp extends StatelessWidget {
  const CalorieTrackerApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Calorie Tracker App',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.green),
        useMaterial3: true,
      ),
      home: const CalorieHomePage(),
    );
  }
}

class CalorieHomePage extends StatefulWidget {
  const CalorieHomePage({super.key});

  @override
  State<CalorieHomePage> createState() => _CalorieHomePageState();
}

class _CalorieHomePageState extends State<CalorieHomePage> {
  final List<Map<String, dynamic>> foodItems = [
    {
      "name": "Apple",
      "calories": 95,
      "imageUrl":
          "https://cdn-icons-png.flaticon.com/512/415/415733.png"
    },
    {
      "name": "Banana",
      "calories": 105,
      "imageUrl":
          "https://cdn-icons-png.flaticon.com/512/415/415732.png"
    },
    {
      "name": "Rice (1 Cup)",
      "calories": 200,
      "imageUrl":
          "https://cdn-icons-png.flaticon.com/512/590/590836.png"
    },
    {
      "name": "Chapati",
      "calories": 120,
      "imageUrl":
          "https://cdn-icons-png.flaticon.com/512/1046/1046844.png"
    },
    {
      "name": "Milk (1 Glass)",
      "calories": 150,
      "imageUrl":
          "https://cdn-icons-png.flaticon.com/512/1046/1046784.png"
    },
  ];

  final List<Map<String, dynamic>> selectedFoods = [];
  int totalCalories = 0;

  void addFood(Map<String, dynamic> food) {
    setState(() {
      selectedFoods.add(food);
      totalCalories += food["calories"] as int;
    });
  }

  void resetTracker() {
    setState(() {
      selectedFoods.clear();
      totalCalories = 0;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("Calorie Tracker"),
        backgroundColor: Theme.of(context).colorScheme.inversePrimary,
      ),
      body: Padding(
        padding: const EdgeInsets.all(12.0),
        child: Column(
          children: [
            // Header
            Container(
              padding: const EdgeInsets.all(16),
              decoration: BoxDecoration(
                color: Colors.green.shade100,
                borderRadius: BorderRadius.circular(12),
              ),
              child: Column(
                children: [
                  const Text(
                    "Today's Total Calories",
                    style: TextStyle(
                      fontSize: 20,
                      fontWeight: FontWeight.bold,
                    ),
                  ),
                  Text(
                    "$totalCalories kcal",
                    style: const TextStyle(
                      fontSize: 32,
                      fontWeight: FontWeight.bold,
                      color: Colors.green,
                    ),
                  ),
                ],
              ),
            ),

            const SizedBox(height: 20),

            // Food list
            Expanded(
              child: ListView.builder(
                itemCount: foodItems.length,
                itemBuilder: (context, index) {
                  var food = foodItems[index];
                  return Card(
                    margin: const EdgeInsets.symmetric(vertical: 8),
                    elevation: 2,
                    child: ListTile(
                      leading: Image.network(food["imageUrl"], height: 40),
                      title: Text(food["name"]),
                      subtitle: Text("${food["calories"]} kcal"),
                      trailing: ElevatedButton(
                        onPressed: () => addFood(food),
                        child: const Text("Add"),
                      ),
                    ),
                  );
                },
              ),
            ),

            const SizedBox(height: 10),

            // Go to Summary
            ElevatedButton.icon(
              onPressed: selectedFoods.isEmpty
                  ? null
                  : () {
                      Navigator.push(
                        context,
                        MaterialPageRoute(
                          builder: (context) => SummaryPage(
                            totalCalories: totalCalories,
                            foods: selectedFoods,
                            onRestart: resetTracker,
                          ),
                        ),
                      );
                    },
              icon: const Icon(Icons.analytics),
              label: const Text("View Summary"),
            ),
          ],
        ),
      ),
    );
  }
}

class SummaryPage extends StatelessWidget {
  final int totalCalories;
  final List<Map<String, dynamic>> foods;
  final VoidCallback onRestart;

  const SummaryPage({
    super.key,
    required this.totalCalories,
    required this.foods,
    required this.onRestart,
  });

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text("Summary")),
      body: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Column(
          children: [
            const Text(
              "Today's Food Summary",
              style: TextStyle(fontSize: 22, fontWeight: FontWeight.bold),
            ),
            const SizedBox(height: 15),
            Expanded(
              child: ListView.builder(
                itemCount: foods.length,
                itemBuilder: (context, index) {
                  var food = foods[index];
                  return Card(
                    child: ListTile(
                      leading: Image.network(food["imageUrl"], height: 40),
                      title: Text(food["name"]),
                      subtitle: Text("${food["calories"]} kcal"),
                    ),
                  );
                },
              ),
            ),
            const SizedBox(height: 15),
            Text(
              "Total: $totalCalories kcal",
              style: const TextStyle(
                fontSize: 26,
                color: Colors.green,
                fontWeight: FontWeight.bold,
              ),
            ),
            const SizedBox(height: 20),
            ElevatedButton.icon(
              onPressed: () {
                onRestart();
                Navigator.pop(context);
              },
              icon: const Icon(Icons.restart_alt),
              label: const Text("Reset Tracker"),
            ),
          ],
        ),
      ),
    );
  }
}
