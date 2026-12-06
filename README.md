### Homework1

```java
public class Homework1 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		int i,j;
		for(i=0; i<10; i++) {
			  for(j=0; j<=i; j++) {
			    System.out.print(" ");
			  }
			  for(; j<=10; j++) {
			    System.out.print("#");
			  }
			  System.out.println();
         }
		
		for(i=0; i<10; i++) {
			  for(j=0; j<=i; j++) {
			    System.out.print("#");
			  }
			  for(; j<=10; j++) {
			    System.out.print(" ");
			  }
			  System.out.println();
	}
		
		for(i=10; i>=0; i--) {
			  for(j=0; j<=i; j++) {
			    System.out.print("#");
			  }
			  for(; j<=10; j++) {
			    System.out.print(" ");
			  }
			  System.out.println();
			  }
		
		for(i=10; i>=0; i--) {
			  for(j=0; j<=i; j++) {
			    System.out.print(" ");
			  }
			  for(; j<=10; j++) {
			    System.out.print("#");
			  }
			  System.out.println();
		}
	}
}
```

![](./image/Homework1.png)
### Homework2
```java
public class HomeWork2 {
    public static void main(String[] args) {
        int i = 1; 
        int j = 1; 
        int k;

        System.out.print(i + "," + j);

        for(int count = 3; count <= 20; count++) {
            k = i + j;                 
            System.out.print("," + k); 

            i = j; 
            j = k; 
        }
    }
}
 ```
![](./image/homework1-1.png)
### Homework3
```java
### Homework3
public class Homework3 {
    public static void main(String[] args) {

        double i = 1;
        double j = 1;
        double k;
        
        for (int count = 3; count <= 20; count++) {
            k = i + j; 
           
            double ratio = k / j; 
            
            System.out.printf("%.6f\n", ratio);
            
          
            i = j;
            j = k;
        }
    }
}

```
![](./image/homework1-2.png)
### Homework4
```java
public class Homework4 {
    public static void main(String[] args) {
        
        // i는 곱하는 수 (1부터 9까지 행 변경)
        for (int i = 1; i <= 9; i++) {
            
            // j는 구구단의 단 (1단부터 9단까지 열 변경)
            for (int j = 1; j <= 9; j++) {
                // \t는 탭 공백으로, 줄을 깔끔하게 맞춰줍니다.
                System.out.print(j + "*" + i + "=" + (j * i) + "\t");
            }
            
            // 한 행(i)의 출력이 끝나면 줄바꿈
            System.out.println();
        }
    }
}
```
![](./image/homework1-3.png)
### Homework5
```java
public class Homework5 {
    public static void main(String[] args) {

        int i, j;
        double radius = 0;
        
        for(i=1; i<=10000000; i++) {
        	if (i % 4 == 1) {
        		radius += 4*(1.0/i);
        	}
        	else if (i % 4 ==3) {
        		radius -= 4*(1.0/i);
        	}
        }
       
        	System.out.printf("%.6f", radius);
    }
}
```
![](./image/Homework5.png)
### Homework5-1
```java
public class Homework5_1 {
    public static void main(String[] args) {

        int i;
        double pi = 0;
        for(i=0; i<=1000000;i++) {
        	if(i%2 == 0) {
        		pi += (Math.pow(3,-i)/(2 * i + 1));
        	}
        	else {
        		pi -= (Math.pow(3, -i)/(2 * i  + 1));
        	}
        }
        pi = pi * Math.sqrt(12);
        System.out.printf("%.6f", pi);
    }
}
```
![](./image/Homework5-1.png)
### Homework6
```java
public class Homework6 {
    public static void main(String[] args) {

        int[][] binomial = new int[n][];

        for (int i = 0; i < n; i++) {
            binomial[i] = new int[i + 1];
            binomial[i][0] = 1; 
            binomial[i][i] = 1; 

            for (int j = 1; j < i; j++) {
           
                binomial[i][j] = binomial[i - 1][j - 1] + binomial[i - 1][j];
            }
        }


        for (int i = 0; i < n; i++) {
            for (int j = 0; j <= i; j++) {
                System.out.print(binomial[i][j] + " ");
            }
            System.out.println();
        }
    }
}
```
![](./image/homework6.png)
### Homework7
```java
public class Homework7 {
    public static void main(String[] args) {

        int data[] = new int[20];
        for (int i = 0; i < 20; i++) {
            data[i] = (int) (Math.random() * 100);
        }

        System.out.println("=== 정렬 전 ===");
        for (int i = 0; i < 20; i++) {
            System.out.print(data[i] + " ");
        }
        System.out.println("\n");

        for (int i = 0; i < data.length - 1; i++) {
            int minIndex = i; 
            
            for (int j = i + 1; j < data.length; j++) {
                if (data[j] < data[minIndex]) {
                    minIndex = j;
                }
            }
            
            int temp = data[i];
            data[i] = data[minIndex];
            data[minIndex] = temp;
        }

        System.out.println("=== 정렬 후 ===");
        for (int i = 0; i < 20; i++) {
            System.out.print(data[i] + " ");
        }
        System.out.println();
    }
}
```
![](./image/homework7.png)
### Homework8
```java
public class Homework8{
    public static void main(String[] args) {
        
        int[][] score = new int[30][4];

        
        for (int i = 0; i < 30; i++) {
            for (int j = 0; j < 4; j++) {
                score[i][j] = (int) (Math.random() * 101); 
            }
        }

        System.out.println("번호\t국어\t영어\t수학\t과학\t총점\t평균");
        System.out.println("-----------------------------------------------------");

       
        for (int i = 0; i < 30; i++) {
            int sum = 0;

            System.out.print((i + 1) + "\t");
            
            for (int j = 0; j < 4; j++) {
                System.out.print(score[i][j] + "\t");
                sum += score[i][j];
            }
            
            double avg = sum / 4.0;
            
            System.out.printf("%d\t%.1f\n", sum, avg);
        }
    }
}
```
![](./image/homework8.png)

### Homework10
```java
public class Main {
	public static void main(String[] args) {
		// TODO Auto-generated method stub
		int array_count, max_value, bin_size, display_scale, hist_size;
		if(args.length !=4)
			return;
		array_count = Integer.parseInt(args[0]);
		max_value = Integer.parseInt(args[1]);
		bin_size = Integer.parseInt(args[2]);
		display_scale = Integer.parseInt(args[3]);
		hist_size = (max_value + bin_size - 1) / bin_size;   // 변경: 올림 계산

		int[] arr = new int[array_count];
		int[] hist = new int[hist_size];
		for (int i=0; i<array_count; i++) {
			arr[i] = (int) (Math.random()*max_value);
		}

		for (int i=0; i<array_count; i++) {
			hist[arr[i]/bin_size]++;
		}

		// 변경: 결과 출력 형식
		System.out.println("int data[" + array_count + "] 0~" + max_value);
		for (int i=0; i<hist_size; i++) {
			int low = i*bin_size;
			int high = Math.min(low + bin_size, max_value) - 1;
			System.out.print(low + "~" + high + "\t\t");
			for (int j=0; j<hist[i]/display_scale; j++) {
				System.out.print("#");
			}
			System.out.println();
		}
	}
}
```
![](./image/homework10.png)

### Homework11
```java
public class Homework11 {
	public static void main(String[] args) {

		int array_count;
		if(args.length !=1)
			return;
		array_count = Integer.parseInt(args[0]);
		int[] arr = new int[array_count];
		for (int i=0; i<array_count; i++) {
			arr[i] = (int) (Math.random()*100);
		}
		for (int i=0; i<array_count; i++) {
			System.out.print(arr[i] + " ");  
		}
		System.out.println();
		double sum = 0;
		for (int i=0; i<array_count; i++) {
			sum+=arr[i];
		}
		System.out.printf("arithematic mean : = %f\n", sum/array_count);
		double prod = 1;
		for (int i=0; i<array_count; i++) {
			prod*=arr[i];
		}
		System.out.printf("harmonic mean : = %f\n", Math.pow(prod, (double)1./array_count));
		
	}
}
```
![](./image/homework11.png)

### Homework13
```java
import java.util.Scanner;

public class Calculator {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);  

        while (true) {
            System.out.print("계산식 입력 (예: 3 + 4) 또는 'exit' 입력: ");
            if (!sc.hasNextLine()) break;
            String input = sc.nextLine().trim();

            if (input.equalsIgnoreCase("exit")) {
                System.out.println("종료합니다.");
                break;
            }

            String[] tokens = input.split("\\s+");   
            if (tokens.length != 3) {
                System.out.println("형식: 숫자 연산자 숫자 (예: 3 + 4)");
                continue;
            }

            try {
                int a = Integer.parseInt(tokens[0]);
                String op = tokens[1];
                int b = Integer.parseInt(tokens[2]);

                if (op.equals("+")) {
                    System.out.println(a + b);
                } else if (op.equals("-")) {
                    System.out.println(a - b);
                } else if (op.equals("*")) {
                    System.out.println(a * b);
                } else if (op.equals("/")) {
                    if (b == 0) System.out.println("0으로 나눌 수 없습니다.");
                    else System.out.println(a / b);
                } else {
                    System.out.println("지원하지 않는 연산자입니다: " + op);
                }
            } catch (NumberFormatException e) {
                System.out.println("숫자가 올바르지 않습니다.");
            }
        }
        sc.close();
    }
}
```
![](./image/homework13.png)

### Homework14
```java
package numbers;
public class Numbers {
	int num[];
	Numbers(int num[]) {
		this.num = num;
	}
	double getTotal() {
		double sum=0;
		for(int i=0; i<num.length; i++) sum+=num[i];
		return sum;
	}
	double getArithmaticMean() {
		return getTotal()/num.length;
	}
	// 조화평균 = n / (1/x1 + 1/x2 + ... + 1/xn)
	double getHarmonicMean() {
		double sum=0;
		for(int i=0; i<num.length; i++) sum+=1.0/num[i];
		return num.length/sum;
	}
	// 기하평균 = (x1 * x2 * ... * xn)^(1/n)
	// 곱이 너무 커지는 것(오버플로)을 막기 위해 로그로 계산: exp( (ln x1 + ... + ln xn) / n )
	double getGeometricMean() {
		double logSum=0;
		for(int i=0; i<num.length; i++) logSum+=Math.log(num[i]);
		return Math.exp(logSum/num.length);
	}
	// 중앙값: 정렬 후 가운데 값 (개수가 짝수이면 가운데 두 값의 평균, 정수로 반환하므로 소수점은 버림)
	int getMedian() {
		sorting();
		int n=num.length;
		if(n%2==1) return num[n/2];
		return (num[n/2-1]+num[n/2])/2;
	}
	// 선택 정렬 (오름차순, 원래 배열을 직접 정렬)
	void sorting() {
		for(int i=0; i<num.length-1; i++) {
			int min=i;
			for(int j=i+1; j<num.length; j++)
				if(num[j]<num[min]) min=j;
			int tmp=num[i];
			num[i]=num[min];
			num[min]=tmp;
		}
	}
	// 도수분포표: start 이상 end 미만 범위를 binSize 간격으로 나누고, # 하나가 scale개를 뜻한다 (남는 개수도 # 하나로 올림)
	void drawHistogram(int start, int end, int binSize, int scale) {
		if(binSize<=0 || scale<=0 || end<=start) {
			System.out.println("start < end 이고, binSize와 scale은 1 이상이어야 합니다.");
			return;
		}
		int histSize=(end-start+binSize-1)/binSize;
		int hist[]=new int[histSize];
		for(int i=0; i<num.length; i++) {
			if(num[i]>=start && num[i]<end)
				hist[(num[i]-start)/binSize]++;
		}
		System.out.println("int data["+num.length+"] "+start+"~"+end);
		for(int i=0; i<histSize; i++) {
			int low=start+i*binSize;
			int high=Math.min(low+binSize, end)-1;
			System.out.print(low+"~"+high+"\t\t");
			for(int j=0; j<(hist[i]+scale-1)/scale; j++) System.out.print("#");
			System.out.println();
		}
	}
	void display() {
		System.out.printf("%3d :", num.length);	
		for(int i=0; i<num.length; i++) 
			System.out.printf("%3d ", num[i]);
		System.out.println();
	}
}

package numbers;
public class NumbersTest {
	public static void main(String[] args) {
		int size=100;
		int data[]=new int[size];
		for(int i=0; i<size; i++) 
			data[i]=(int)(Math.random()*100);
		Numbers obj = new Numbers(data);
		obj.display();
		System.out.printf("Arithmetic Mean : %5.2f\n", obj.getArithmaticMean());
		System.out.printf("Geometric Mean : %5.2f\n", obj.getGeometricMean());	
		System.out.printf("Harmonic Mean : %5.2f\n", obj.getHarmonicMean());
		System.out.printf("Median : %d\n", obj.getMedian());
		obj.drawHistogram(0,100,10,10);	// start, end, binSize, scale
	}
}

```
![](./image/homework14.png)

### 2048game
```import javax.swing.*;
import java.awt.*;
import java.awt.event.KeyAdapter;
import java.awt.event.KeyEvent;
import java.awt.geom.AffineTransform;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import java.util.Random;
import java.util.prefs.Preferences;

/**
 * 2048 게임 (파일 하나로 구성, 애니메이션 포함).
 * 방향키/WASD: 이동, R: 새 게임, C: 2048 달성 후 계속하기.
 *
 * 실행: javac -d out src/Game2048.java && java -cp out Game2048
 */
public class Game2048 extends JPanel {

    // ───────────────────────────── 게임 로직 ─────────────────────────────

    /** 타일 하나가 이번 이동에서 어디서 어디로 움직였는지. */
    record Move(int fromR, int fromC, int toR, int toC, int value) {}

    /** 4x4 보드 상태와 이동 규칙. UI와 독립적이라 따로 테스트할 수 있다. */
    static class Board {
        enum Direction { UP, DOWN, LEFT, RIGHT }

        static final int SIZE = 4;
        static final int WIN_TILE = 2048;

        private final int[][] grid = new int[SIZE][SIZE];
        private final Random random;
        private int score;
        private boolean won;

        // 직전 이동의 결과 (애니메이션용)
        private final List<Move> lastMoves = new ArrayList<>();
        private final boolean[][] lastMerged = new boolean[SIZE][SIZE];
        private int spawnR = -1, spawnC = -1;

        Board() { this(new Random()); }

        Board(Random random) {
            this.random = random;
            reset();
        }

        void reset() {
            for (int[] row : grid) Arrays.fill(row, 0);
            score = 0;
            won = false;
            lastMoves.clear();
            clearMerged();
            addRandomTile();
            addRandomTile();
        }

        int get(int r, int c) { return grid[r][c]; }
        int getScore() { return score; }
        boolean hasWon() { return won; }
        List<Move> lastMoves() { return lastMoves; }
        boolean wasMerged(int r, int c) { return lastMerged[r][c]; }
        boolean wasSpawned(int r, int c) { return r == spawnR && c == spawnC; }

        /** 이동을 수행하고, 보드가 바뀌었으면 새 타일을 추가한 뒤 true를 반환한다. */
        boolean move(Direction dir) {
            List<Move> moves = new ArrayList<>();
            boolean[][] merged = new boolean[SIZE][SIZE];
            boolean changed = false;

            for (int i = 0; i < SIZE; i++) {
                int[] line = new int[SIZE];
                for (int j = 0; j < SIZE; j++) {
                    int[] rc = cell(i, j, dir);
                    line[j] = grid[rc[0]][rc[1]];
                }
                int[] result = slideAndMerge(line, i, dir, moves, merged);
                if (!Arrays.equals(line, result)) {
                    changed = true;
                    for (int j = 0; j < SIZE; j++) {
                        int[] rc = cell(i, j, dir);
                        grid[rc[0]][rc[1]] = result[j];
                    }
                }
            }
            if (!changed) return false;

            lastMoves.clear();
            lastMoves.addAll(moves);
            for (int r = 0; r < SIZE; r++) lastMerged[r] = merged[r];
            addRandomTile();
            return true;
        }

        boolean canMove() {
            for (int r = 0; r < SIZE; r++) {
                for (int c = 0; c < SIZE; c++) {
                    int v = grid[r][c];
                    if (v == 0) return true;
                    if (c + 1 < SIZE && grid[r][c + 1] == v) return true;
                    if (r + 1 < SIZE && grid[r + 1][c] == v) return true;
                }
            }
            return false;
        }

        /** 줄 i의 j번째 칸(이동 방향 쪽이 j=0)의 실제 좌표. */
        private static int[] cell(int i, int j, Direction dir) {
            return switch (dir) {
                case LEFT -> new int[]{i, j};
                case RIGHT -> new int[]{i, SIZE - 1 - j};
                case UP -> new int[]{j, i};
                case DOWN -> new int[]{SIZE - 1 - j, i};
            };
        }

        /** 0이 아닌 값을 앞으로 모으고, 인접한 같은 값은 한 번씩만 합친다. 각 타일의 이동을 기록한다. */
        private int[] slideAndMerge(int[] line, int i, Direction dir, List<Move> moves, boolean[][] merged) {
            int[] result = new int[SIZE];
            int pos = 0;
            int pendingVal = 0, pendingSrc = -1;

            for (int j = 0; j < SIZE; j++) {
                int v = line[j];
                if (v == 0) continue;
                if (pendingVal == 0) {
                    pendingVal = v;
                    pendingSrc = j;
                } else if (pendingVal == v) {
                    int sum = v * 2;
                    result[pos] = sum;
                    record(moves, i, dir, pendingSrc, pos, v);
                    record(moves, i, dir, j, pos, v);
                    int[] rc = cell(i, pos, dir);
                    merged[rc[0]][rc[1]] = true;
                    score += sum;
                    if (sum == WIN_TILE) won = true;
                    pos++;
                    pendingVal = 0;
                } else {
                    result[pos] = pendingVal;
                    record(moves, i, dir, pendingSrc, pos, pendingVal);
                    pos++;
                    pendingVal = v;
                    pendingSrc = j;
                }
            }
            if (pendingVal != 0) {
                result[pos] = pendingVal;
                record(moves, i, dir, pendingSrc, pos, pendingVal);
            }
            return result;
        }

        private static void record(List<Move> moves, int i, Direction dir, int from, int to, int value) {
            int[] a = cell(i, from, dir), b = cell(i, to, dir);
            moves.add(new Move(a[0], a[1], b[0], b[1], value));
        }

        private void addRandomTile() {
            List<int[]> empty = new ArrayList<>();
            for (int r = 0; r < SIZE; r++)
                for (int c = 0; c < SIZE; c++)
                    if (grid[r][c] == 0) empty.add(new int[]{r, c});
            if (empty.isEmpty()) { spawnR = spawnC = -1; return; }
            int[] pick = empty.get(random.nextInt(empty.size()));
            grid[pick[0]][pick[1]] = random.nextInt(10) == 0 ? 4 : 2;
            spawnR = pick[0];
            spawnC = pick[1];
        }

        private void clearMerged() {
            for (boolean[] row : lastMerged) Arrays.fill(row, false);
        }

        /** 테스트용: 보드 상태를 직접 지정한다. */
        void setGrid(int[][] values) {
            for (int r = 0; r < SIZE; r++) System.arraycopy(values[r], 0, grid[r], 0, SIZE);
        }
    }

    // ───────────────────────────── 화면 / 애니메이션 ─────────────────────────────

    private static final int TILE = 100;
    private static final int GAP = 12;
    private static final int HEADER = 90;
    private static final int BOARD_PX = Board.SIZE * TILE + (Board.SIZE + 1) * GAP;

    private static final long SLIDE_MS = 110;   // 타일 미끄러짐
    private static final long POP_MS = 140;     // 합쳐진 타일 튀어오름 / 새 타일 등장
    private static final long SCORE_MS = 600;   // "+점수" 떠오름

    private static final Color BG = new Color(0xFAF8EF);
    private static final Color BOARD_BG = new Color(0xBBADA0);
    private static final Color EMPTY = new Color(0xCDC1B4);
    private static final Color DARK_TEXT = new Color(0x776E65);
    private static final Color LIGHT_TEXT = new Color(0xF9F6F2);

    private final Board board = new Board();
    private final Preferences prefs = Preferences.userNodeForPackage(Game2048.class);
    private int best = prefs.getInt("best", 0);
    private boolean keepPlaying;

    private long animStart = -1;     // -1이면 애니메이션 없음
    private int scoreGain;
    private final Timer timer = new Timer(1000 / 60, e -> tick());

    public Game2048() {
        setPreferredSize(new Dimension(BOARD_PX + 2 * GAP, BOARD_PX + HEADER + 2 * GAP));
        setBackground(BG);
        setFocusable(true);
        addKeyListener(new KeyAdapter() {
            @Override
            public void keyPressed(KeyEvent e) { handleKey(e.getKeyCode()); }
        });
        startAnimation(0); // 첫 두 타일 등장 애니메이션
    }

    private void handleKey(int key) {
        if (key == KeyEvent.VK_R) {
            board.reset();
            keepPlaying = false;
            startAnimation(0);
            return;
        }
        if (board.hasWon() && !keepPlaying) {
            if (key == KeyEvent.VK_C) {
                keepPlaying = true;
                repaint();
            }
            return;
        }
        if (!board.canMove()) return;

        Board.Direction dir = switch (key) {
            case KeyEvent.VK_LEFT, KeyEvent.VK_A -> Board.Direction.LEFT;
            case KeyEvent.VK_RIGHT, KeyEvent.VK_D -> Board.Direction.RIGHT;
            case KeyEvent.VK_UP, KeyEvent.VK_W -> Board.Direction.UP;
            case KeyEvent.VK_DOWN, KeyEvent.VK_S -> Board.Direction.DOWN;
            default -> null;
        };
        if (dir == null) return;

        int before = board.getScore();
        if (board.move(dir)) {
            if (board.getScore() > best) {
                best = board.getScore();
                prefs.putInt("best", best);
            }
            startAnimation(board.getScore() - before);
        }
    }

    /** 새 애니메이션 시작. 진행 중이던 애니메이션은 즉시 대체된다(빠른 입력에도 끊김 없음). */
    private void startAnimation(int gain) {
        scoreGain = gain;
        animStart = System.nanoTime();
        timer.start();
        repaint();
    }

    private long elapsedMs() {
        return animStart < 0 ? Long.MAX_VALUE : (System.nanoTime() - animStart) / 1_000_000;
    }

    private void tick() {
        if (elapsedMs() > SLIDE_MS + SCORE_MS) {
            animStart = -1;
            timer.stop();
        }
        repaint();
    }

    private boolean animating() {
        return elapsedMs() < SLIDE_MS + POP_MS;
    }

    @Override
    protected void paintComponent(Graphics g0) {
        super.paintComponent(g0);
        Graphics2D g = (Graphics2D) g0;
        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        g.setRenderingHint(RenderingHints.KEY_TEXT_ANTIALIASING, RenderingHints.VALUE_TEXT_ANTIALIAS_ON);

        long t = elapsedMs();
        drawHeader(g, t);

        int ox = GAP, oy = HEADER + GAP;
        g.setColor(BOARD_BG);
        g.fillRoundRect(ox, oy, BOARD_PX, BOARD_PX, 16, 16);
        for (int r = 0; r < Board.SIZE; r++)
            for (int c = 0; c < Board.SIZE; c++)
                drawTile(g, 0, tileX(c), tileY(r), 1.0);

        boolean sliding = t < SLIDE_MS && !board.lastMoves().isEmpty();
        if (sliding) {
            // 1단계: 이동 전 값의 타일들이 출발점 → 도착점으로 미끄러진다.
            double p = easeOut(t / (double) SLIDE_MS);
            for (Move m : board.lastMoves()) {
                double x = lerp(tileX(m.fromC()), tileX(m.toC()), p);
                double y = lerp(tileY(m.fromR()), tileY(m.toR()), p);
                drawTile(g, m.value(), x, y, 1.0);
            }
        } else {
            // 2단계: 최종 보드. 합쳐진 타일은 튀어오르고, 새 타일은 커지며 등장한다.
            double p = Math.min(1.0, Math.max(0, t - (board.lastMoves().isEmpty() ? 0 : SLIDE_MS)) / (double) POP_MS);
            for (int r = 0; r < Board.SIZE; r++) {
                for (int c = 0; c < Board.SIZE; c++) {
                    int v = board.get(r, c);
                    if (v == 0) continue;
                    double scale = 1.0;
                    if (p < 1.0) {
                        if (board.lastMoves().isEmpty()) scale = easeOut(p);          // 새 게임: 전부 등장
                        else if (board.wasSpawned(r, c)) scale = easeOut(p);
                        else if (board.wasMerged(r, c)) scale = 1.0 + 0.2 * Math.sin(Math.PI * p);
                    }
                    if (scale > 0.01) drawTile(g, v, tileX(c), tileY(r), scale);
                }
            }
        }

        if (!animating()) {
            if (board.hasWon() && !keepPlaying) {
                drawOverlay(g, ox, oy, "You Win!", "C: 계속하기   R: 새 게임", new Color(237, 194, 46, 160));
            } else if (!board.canMove()) {
                drawOverlay(g, ox, oy, "Game Over", "R: 새 게임", new Color(238, 228, 218, 190));
            }
        }
    }

    private static int tileX(int c) { return GAP + GAP + c * (TILE + GAP); }
    private static int tileY(int r) { return HEADER + GAP + GAP + r * (TILE + GAP); }
    private static double lerp(double a, double b, double p) { return a + (b - a) * p; }
    private static double easeOut(double p) { return 1 - Math.pow(1 - p, 3); }

    private void drawHeader(Graphics2D g, long t) {
        g.setColor(DARK_TEXT);
        g.setFont(new Font("SansSerif", Font.BOLD, 48));
        g.drawString("2048", GAP, 60);

        int scoreX = BOARD_PX + GAP - 210;
        drawScoreBox(g, "SCORE", board.getScore(), scoreX, 18);
        drawScoreBox(g, "BEST", best, BOARD_PX + GAP - 100, 18);

        // "+N" 이 점수 상자에서 위로 떠오르며 사라진다.
        if (scoreGain > 0 && t < SLIDE_MS + SCORE_MS) {
            double p = t / (double) (SLIDE_MS + SCORE_MS);
            int alpha = (int) (255 * (1 - p));
            g.setColor(new Color(119, 110, 101, Math.max(0, alpha)));
            g.setFont(new Font("SansSerif", Font.BOLD, 20));
            drawCentered(g, "+" + scoreGain, scoreX, (int) (40 - 35 * p), 100, 30);
        }
    }

    private void drawScoreBox(Graphics2D g, String label, int value, int x, int y) {
        int w = 100, h = 56;
        g.setColor(BOARD_BG);
        g.fillRoundRect(x, y, w, h, 8, 8);
        g.setColor(new Color(0xEEE4DA));
        g.setFont(new Font("SansSerif", Font.BOLD, 13));
        drawCentered(g, label, x, y + 4, w, 20);
        g.setColor(Color.WHITE);
        g.setFont(new Font("SansSerif", Font.BOLD, 22));
        drawCentered(g, String.valueOf(value), x, y + 22, w, 30);
    }

    /** (x, y)를 왼쪽 위로 하는 칸에 타일을 그린다. scale은 칸 중심 기준 확대/축소. */
    private void drawTile(Graphics2D g, int value, double x, double y, double scale) {
        AffineTransform saved = g.getTransform();
        g.translate(x + TILE / 2.0, y + TILE / 2.0);
        g.scale(scale, scale);
        g.translate(-TILE / 2.0, -TILE / 2.0);

        g.setColor(tileColor(value));
        g.fillRoundRect(0, 0, TILE, TILE, 10, 10);
        if (value != 0) {
            g.setColor(value <= 4 ? DARK_TEXT : LIGHT_TEXT);
            int size = value < 100 ? 48 : value < 1000 ? 40 : value < 10000 ? 32 : 26;
            g.setFont(new Font("SansSerif", Font.BOLD, size));
            drawCentered(g, String.valueOf(value), 0, 0, TILE, TILE);
        }
        g.setTransform(saved);
    }

    private void drawOverlay(Graphics2D g, int x, int y, String title, String hint, Color color) {
        g.setColor(color);
        g.fillRoundRect(x, y, BOARD_PX, BOARD_PX, 16, 16);
        g.setColor(DARK_TEXT);
        g.setFont(new Font("SansSerif", Font.BOLD, 52));
        drawCentered(g, title, x, y + BOARD_PX / 2 - 60, BOARD_PX, 80);
        g.setFont(new Font("SansSerif", Font.PLAIN, 20));
        drawCentered(g, hint, x, y + BOARD_PX / 2 + 10, BOARD_PX, 40);
    }

    private static void drawCentered(Graphics2D g, String text, int x, int y, int w, int h) {
        FontMetrics fm = g.getFontMetrics();
        int tx = x + (w - fm.stringWidth(text)) / 2;
        int ty = y + (h - fm.getHeight()) / 2 + fm.getAscent();
        g.drawString(text, tx, ty);
    }

    private static Color tileColor(int value) {
        return switch (value) {
            case 0 -> EMPTY;
            case 2 -> new Color(0xEEE4DA);
            case 4 -> new Color(0xEDE0C8);
            case 8 -> new Color(0xF2B179);
            case 16 -> new Color(0xF59563);
            case 32 -> new Color(0xF67C5F);
            case 64 -> new Color(0xF65E3B);
            case 128 -> new Color(0xEDCF72);
            case 256 -> new Color(0xEDCC61);
            case 512 -> new Color(0xEDC850);
            case 1024 -> new Color(0xEDC53F);
            case 2048 -> new Color(0xEDC22E);
            default -> new Color(0x3C3A32);
        };
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame frame = new JFrame("2048");
            Game2048 game = new Game2048();
            frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            frame.setResizable(false);
            frame.add(game);
            frame.pack();
            frame.setLocationRelativeTo(null);
            frame.setVisible(true);
            game.requestFocusInWindow();
        });
    }
}

```
![](./image/2048game.png)
