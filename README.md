## Hướng dẫn Build

### 1. Di chuyển vào thư mục source code

```bash
cd incompleted
```

### 2. Build project

```bash
make
```

## Hướng dẫn Test

### Chạy test với một file

Ví dụ:
```bash
./kplc ../tests/example1.kpl
```

### Chạy test với tất cả các ví dụ

Để test tất cả các ví dụ mẫu:

```bash
# Từ thư mục incompleted/
for i in {1..6}; do
    echo "=== Testing example$i.kpl ==="
    ./kplc ../tests/example$i.kpl
    echo ""
done
```

Hoặc test từng file một:

```bash
./kplc ../tests/example1.kpl
./kplc ../tests/example2.kpl
./kplc ../tests/example3.kpl
./kplc ../tests/example4.kpl
./kplc ../tests/example5.kpl
./kplc ../tests/example6.kpl
```

### So sánh kết quả

Để so sánh kết quả với output mong đợi:

```bash
# Từ thư mục incompleted/
./kplc ../tests/example1.kpl > output1.txt
diff output1.txt ../tests/result1.txt
```