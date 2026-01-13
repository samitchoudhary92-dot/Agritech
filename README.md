name: agri_app
description: A starter Flutter agriculture app (local-first)
publish_to: "none"
version: 0.1.0

environment:
  sdk: ">=2.18.0 <4.0.0"

dependencies:
  flutter:
    sdk: flutter
  flutter_riverpod: ^2.3.6
  hive: ^2.2.3
  hive_flutter: ^1.1.0
  http: ^1.1.0
  intl: ^0.18.0

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^2.0.0

flutter:
  uses-material-design: trueimport 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:hive_flutter/hive_flutter.dart';
import 'screens/home_screen.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Hive.initFlutter();
  // open a simple box to store crops as JSON maps
  await Hive.openBox('crops');
  runApp(const ProviderScope(child: AgriApp()));
}

class AgriApp extends StatelessWidget {
  const AgriApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Agri App',
      theme: ThemeData(
        primarySwatch: Colors.green,
        useMaterial3: true,
      ),
      home: const HomeScreen(),
    );
  }
}import 'package:flutter/foundation.dart';

class Crop {
  final String id;
  final String name;
  final String variety;
  final DateTime plantedOn;
  final DateTime? expectedHarvest;

  Crop({
    required this.id,
    required this.name,
    required this.variety,
    required this.plantedOn,
    this.expectedHarvest,
  });

  Crop copyWith({
    String? id,
    String? name,
    String? variety,
    DateTime? plantedOn,
    DateTime? expectedHarvest,
  }) {
    return Crop(
      id: id ?? this.id,
      name: name ?? this.name,
      variety: variety ?? this.variety,
      plantedOn: plantedOn ?? this.plantedOn,
      expectedHarvest: expectedHarvest ?? this.expectedHarvest,
    );
  }

  Map<String, dynamic> toJson() => {
        'id': id,
        'name': name,
        'variety': variety,
        'plantedOn': plantedOn.toIso8601String(),
        'expectedHarvest': expectedHarvest?.toIso8601String(),
      };

  factory Crop.fromJson(Map<String, dynamic> json) => Crop(
        id: json['id'] as String,
        name: json['name'] as String,
        variety: json['variety'] as String,
        plantedOn: DateTime.parse(json['plantedOn'] as String),
        expectedHarvest: json['expectedHarvest'] != null
            ? DateTime.parse(json['expectedHarvest'] as String)
            : null,
      );

  @override
  String toString() =>
      'Crop(id: $id, name: $name, variety: $variety, plantedOn: $plantedOn)';
}import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:hive/hive.dart';
import '../models/crop.dart';

final cropListProvider =
    StateNotifierProvider<CropListNotifier, List<Crop>>((ref) {
  return CropListNotifier()..loadCrops();
});

class CropListNotifier extends StateNotifier<List<Crop>> {
  CropListNotifier() : super([]);

  late Box _box;

  Future<void> loadCrops() async {
    _box = Hive.box('crops');
    final loaded = _box.keys.map((key) {
      final raw = _box.get(key);
      if (raw is Map) {
        return Crop.fromJson(Map<String, dynamic>.from(raw));
      }
      return null;
    }).whereType<Crop>().toList();
    // sort newest first
    loaded.sort((a, b) => b.plantedOn.compareTo(a.plantedOn));
    state = loaded;
  }

  Future<void> addCrop(Crop crop) async {
    await _box.put(crop.id, crop.toJson());
    state = [crop, ...state];
  }

  Future<void> deleteCrop(String id) async {
    await _box.delete(id);
    state = state.where((c) => c.id != id).toList();
  }
}import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:intl/intl.dart';
import '../providers/crop_provider.dart';
import 'add_crop_screen.dart';
import '../widgets/crop_card.dart';

class HomeScreen extends ConsumerWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final crops = ref.watch(cropListProvider);

    return Scaffold(
      appBar: AppBar(
        title: const Text('My Crops'),
        centerTitle: true,
      ),
      body: crops.isEmpty
          ? Center(
              child: Padding(
                padding: const EdgeInsets.all(24.0),
                child: Column(
                  mainAxisSize: MainAxisSize.min,
                  children: [
                    const Icon(Icons.agriculture, size: 64, color: Colors.green),
                    const SizedBox(height: 12),
                    const Text(
                      'No crops yet',
                      style:
                          TextStyle(fontSize: 18, fontWeight: FontWeight.w600),
                    ),
                    const SizedBox(height: 8),
                    const Text(
                      'Tap + to add your first crop and track planting/harvest dates.',
                      textAlign: TextAlign.center,
                    ),
                    const SizedBox(height: 16),
                    ElevatedButton.icon(
                      onPressed: () {
                        Navigator.of(context).push(MaterialPageRoute(
                            builder: (_) => const AddCropScreen()));
                      },
                      icon: const Icon(Icons.add),
                      label: const Text('Add crop'),
                    ),
                  ],
                ),
              ),
            )
          : ListView.separated(
              padding: const EdgeInsets.all(12),
              itemBuilder: (context, index) {
                final crop = crops[index];
                return Dismissible(
                  key: ValueKey(crop.id),
                  background: Container(
                    color: Colors.redAccent,
                    alignment: Alignment.centerRight,
                    padding: const EdgeInsets.only(right: 20),
                    child: const Icon(Icons.delete, color: Colors.white),
                  ),
                  direction: DismissDirection.endToStart,
                  onDismissed: (_) {
                    ref.read(cropListProvider.notifier).deleteCrop(crop.id);
                    ScaffoldMessenger.of(context).showSnackBar(
                        SnackBar(content: Text('${crop.name} deleted')));
                  },
                  child: CropCard(crop: crop),
                );
              },
              separatorBuilder: (_, __) => const SizedBox(height: 8),
              itemCount: crops.length,
            ),
      floatingActionButton: FloatingActionButton(
        onPressed: () {
          Navigator.of(context)
              .push(MaterialPageRoute(builder: (_) => const AddCropScreen()));
        },
        child: const Icon(Icons.add),
      ),
    );
  }
}import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:intl/intl.dart';
import '../models/crop.dart';
import '../providers/crop_provider.dart';

class AddCropScreen extends ConsumerStatefulWidget {
  const AddCropScreen({super.key});

  @override
  ConsumerState<AddCropScreen> createState() => _AddCropScreenState();
}

class _AddCropScreenState extends ConsumerState<AddCropScreen> {
  final _formKey = GlobalKey<FormState>();
  final _nameCtrl = TextEditingController();
  final _varietyCtrl = TextEditingController();
  DateTime? _plantedOn;
  DateTime? _expectedHarvest;

  @override
  void dispose() {
    _nameCtrl.dispose();
    _varietyCtrl.dispose();
    super.dispose();
  }

  Future<void> _pickDate(BuildContext context, DateTime? initial,
      ValueChanged<DateTime> onPicked) async {
    final now = DateTime.now();
    final picked = await showDatePicker(
      context: context,
      initialDate: initial ?? now,
      firstDate: DateTime(now.year - 5),
      lastDate: DateTime(now.year + 5),
    );
    if (picked != null) onPicked(picked);
  }

  @override
  Widget build(BuildContext context) {
    final formatter = DateFormat.yMMMd();
    return Scaffold(
      appBar: AppBar(title: const Text('Add Crop')),
      body: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Form(
          key: _formKey,
          child: Column(
            children: [
              TextFormField(
                controller: _nameCtrl,
                decoration: const InputDecoration(labelText: 'Crop name'),
                validator: (v) => (v == null || v.trim().isEmpty)
                    ? 'Enter a crop name'
                    : null,
              ),
              const SizedBox(height: 12),
              TextFormField(
                controller: _varietyCtrl,
                decoration: const InputDecoration(labelText: 'Variety (optional)'),
              ),
              const SizedBox(height: 12),
              Row(
                children: [
                  Expanded(
                    child: Text(
                      _plantedOn == null
                          ? 'Planted on: not selected'
                          : 'Planted on: ${formatter.format(_plantedOn!)}',
                    ),
                  ),
                  TextButton(
                    onPressed: () {
                      _pickDate(context, _plantedOn, (d) {
                        setState(() => _plantedOn = d);
                      });
                    },
                    child: const Text('Select'),
                  ),
                ],
              ),
              Row(
                children: [
                  Expanded(
                    child: Text(
                      _expectedHarvest == null
                          ? 'Expected harvest: not set'
                          : 'Expected harvest: ${formatter.format(_expectedHarvest!)}',
                    ),
                  ),
                  TextButton(
                    onPressed: () {
                      _pickDate(context, _expectedHarvest, (d) {
                        setState(() => _expectedHarvest = d);
                      });
                    },
                    child: const Text('Select'),
                  ),
                ],
              ),
              const Spacer(),
              SizedBox(
                width: double.infinity,
                child: ElevatedButton(
                  onPressed: () {
                    if (_formKey.currentState?.validate() ?? false) {
                      final id = DateTime.now().millisecondsSinceEpoch.toString();
                      final crop = Crop(
                        id: id,
                        name: _nameCtrl.text.trim(),
                        variety: _varietyCtrl.text.trim(),
                        plantedOn: _plantedOn ?? DateTime.now(),
                        expectedHarvest: _expectedHarvest,
                      );
                      ref.read(cropListProvider.notifier).addCrop(crop);
                      Navigator.of(context).pop();
                    }
                  },
                  child: const Text('Save crop'),
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }
}import 'package:flutter/material.dart';
import 'package:intl/intl.dart';
import '../models/crop.dart';

class CropCard extends StatelessWidget {
  final Crop crop;
  const CropCard({super.key, required this.crop});

  @override
  Widget build(BuildContext context) {
    final fmt = DateFormat.yMMMd();
    final planted = fmt.format(crop.plantedOn);
    final harvest = crop.expectedHarvest != null ? fmt.format(crop.expectedHarvest!) : '—';
    return Card(
      elevation: 2,
      child: ListTile(
        leading: const Icon(Icons.grass, color: Colors.green),
        title: Text(crop.name, style: const TextStyle(fontWeight: FontWeight.bold)),
        subtitle: Text('${crop.variety.isEmpty ? 'Variety: —' : 'Variety: ${crop.variety}'}\nPlanted: $planted\nHarvest: $harvest'),
        isThreeLine: true,
      ),
    );
  }
}import 'dart:convert';
import 'package:http/http.dart' as http;

/// Simple placeholder weather service. Provide your OpenWeatherMap API key
/// and call fetchCurrentWeather(lat, lon).
class WeatherService {
  final String apiKey;
  WeatherService(this.apiKey);

  Future<Map<String, dynamic>?> fetchCurrentWeather(double lat, double lon) async {
    final url =
        'https://api.openweathermap.org/data/2.5/weather?lat=$lat&lon=$lon&units=metric&appid=$apiKey';
    final r = await http.get(Uri.parse(url));
    if (r.statusCode == 200) {
      return jsonDecode(r.body) as Map<String, dynamic>;
    }
    return null;
  }
}
