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
```Board java
import java.util.ArrayList;
import java.util.List;
import java.util.Random;

/** 2048 게임 로직 (UI와 분리). */
public class Board {
    public enum Direction { UP, DOWN, LEFT, RIGHT }

    public static final int SIZE = 4;
    public static final int WIN_TILE = 2048;

    private final int[][] grid = new int[SIZE][SIZE];
    private final Random random;
    private int score;
    private boolean won;

    public Board() {
        this(new Random());
    }

    public Board(Random random) {
        this.random = random;
        reset();
    }

    public void reset() {
        for (int[] row : grid) {
            java.util.Arrays.fill(row, 0);
        }
        score = 0;
        won = false;
        addRandomTile();
        addRandomTile();
    }

    public int get(int row, int col) {
        return grid[row][col];
    }

    public int getScore() {
        return score;
    }

    public boolean hasWon() {
        return won;
    }

    /** 이동을 수행하고, 보드가 바뀌었으면 새 타일을 추가한 뒤 true를 반환한다. */
    public boolean move(Direction dir) {
        boolean moved = false;
        for (int i = 0; i < SIZE; i++) {
            int[] line = readLine(i, dir);
            int[] merged = slideAndMerge(line);
            if (!java.util.Arrays.equals(line, merged)) {
                moved = true;
                writeLine(i, dir, merged);
            }
        }
        if (moved) {
            addRandomTile();
        }
        return moved;
    }

    public boolean canMove() {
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

    /** 한 줄을 "이동 방향 쪽이 index 0"이 되도록 읽는다. */
    private int[] readLine(int i, Direction dir) {
        int[] line = new int[SIZE];
        for (int j = 0; j < SIZE; j++) {
            line[j] = switch (dir) {
                case LEFT -> grid[i][j];
                case RIGHT -> grid[i][SIZE - 1 - j];
                case UP -> grid[j][i];
                case DOWN -> grid[SIZE - 1 - j][i];
            };
        }
        return line;
    }

    private void writeLine(int i, Direction dir, int[] line) {
        for (int j = 0; j < SIZE; j++) {
            switch (dir) {
                case LEFT -> grid[i][j] = line[j];
                case RIGHT -> grid[i][SIZE - 1 - j] = line[j];
                case UP -> grid[j][i] = line[j];
                case DOWN -> grid[SIZE - 1 - j][i] = line[j];
            }
        }
    }

    /** 0이 아닌 값을 앞으로 모으고, 인접한 같은 값은 한 번씩만 합친다. */
    private int[] slideAndMerge(int[] line) {
        int[] result = new int[SIZE];
        int pos = 0;
        int pending = 0;
        for (int v : line) {
            if (v == 0) continue;
            if (pending == 0) {
                pending = v;
            } else if (pending == v) {
                int sum = v * 2;
                result[pos++] = sum;
                score += sum;
                if (sum == WIN_TILE) won = true;
                pending = 0;
            } else {
                result[pos++] = pending;
                pending = v;
            }
        }
        if (pending != 0) result[pos] = pending;
        return result;
    }

    private void addRandomTile() {
        List<int[]> empty = new ArrayList<>();
        for (int r = 0; r < SIZE; r++) {
            for (int c = 0; c < SIZE; c++) {
                if (grid[r][c] == 0) empty.add(new int[]{r, c});
            }
        }
        if (empty.isEmpty()) return;
        int[] cell = empty.get(random.nextInt(empty.size()));
        grid[cell[0]][cell[1]] = random.nextInt(10) == 0 ? 4 : 2;
    }

    /** 테스트용: 보드 상태를 직접 지정한다. */
    void setGrid(int[][] values) {
        for (int r = 0; r < SIZE; r++) {
            System.arraycopy(values[r], 0, grid[r], 0, SIZE);
        }
    }
}
```
```Game2048.java
import javax.swing.*;
import java.awt.*;
import java.awt.event.KeyAdapter;
import java.awt.event.KeyEvent;
import java.util.prefs.Preferences;

/** 2048 게임 Swing UI. 방향키/WASD로 이동, R로 재시작. */
public class Game2048 extends JPanel {
    private static final int TILE = 100;
    private static final int GAP = 12;
    private static final int HEADER = 90;
    private static final int BOARD_PX = Board.SIZE * TILE + (Board.SIZE + 1) * GAP;

    private static final Color BG = new Color(0xFAF8EF);
    private static final Color BOARD_BG = new Color(0xBBADA0);
    private static final Color EMPTY = new Color(0xCDC1B4);
    private static final Color DARK_TEXT = new Color(0x776E65);
    private static final Color LIGHT_TEXT = new Color(0xF9F6F2);

    private final Board board = new Board();
    private final Preferences prefs = Preferences.userNodeForPackage(Game2048.class);
    private int best = prefs.getInt("best", 0);
    private boolean keepPlaying;

    public Game2048() {
        setPreferredSize(new Dimension(BOARD_PX + 2 * GAP, BOARD_PX + HEADER + 2 * GAP));
        setBackground(BG);
        setFocusable(true);
        addKeyListener(new KeyAdapter() {
            @Override
            public void keyPressed(KeyEvent e) {
                handleKey(e.getKeyCode());
            }
        });
    }

    private void handleKey(int key) {
        if (key == KeyEvent.VK_R) {
            board.reset();
            keepPlaying = false;
            repaint();
            return;
        }
        boolean showingWin = board.hasWon() && !keepPlaying;
        if (showingWin) {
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
        if (dir != null && board.move(dir)) {
            if (board.getScore() > best) {
                best = board.getScore();
                prefs.putInt("best", best);
            }
            repaint();
        }
    }

    @Override
    protected void paintComponent(Graphics g0) {
        super.paintComponent(g0);
        Graphics2D g = (Graphics2D) g0;
        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        g.setRenderingHint(RenderingHints.KEY_TEXT_ANTIALIASING, RenderingHints.VALUE_TEXT_ANTIALIAS_ON);

        drawHeader(g);

        int ox = GAP, oy = HEADER + GAP;
        g.setColor(BOARD_BG);
        g.fillRoundRect(ox, oy, BOARD_PX, BOARD_PX, 16, 16);

        for (int r = 0; r < Board.SIZE; r++) {
            for (int c = 0; c < Board.SIZE; c++) {
                int x = ox + GAP + c * (TILE + GAP);
                int y = oy + GAP + r * (TILE + GAP);
                drawTile(g, board.get(r, c), x, y);
            }
        }

        if (board.hasWon() && !keepPlaying) {
            drawOverlay(g, ox, oy, "You Win!", "C: 계속하기   R: 새 게임", new Color(237, 194, 46, 160));
        } else if (!board.canMove()) {
            drawOverlay(g, ox, oy, "Game Over", "R: 새 게임", new Color(238, 228, 218, 190));
        }
    }

    private void drawHeader(Graphics2D g) {
        g.setColor(DARK_TEXT);
        g.setFont(new Font("SansSerif", Font.BOLD, 48));
        g.drawString("2048", GAP, 60);

        drawScoreBox(g, "SCORE", board.getScore(), BOARD_PX + GAP - 210, 18);
        drawScoreBox(g, "BEST", best, BOARD_PX + GAP - 100, 18);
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

    private void drawTile(Graphics2D g, int value, int x, int y) {
        g.setColor(tileColor(value));
        g.fillRoundRect(x, y, TILE, TILE, 10, 10);
        if (value == 0) return;

        g.setColor(value <= 4 ? DARK_TEXT : LIGHT_TEXT);
        int size = value < 100 ? 48 : value < 1000 ? 40 : value < 10000 ? 32 : 26;
        g.setFont(new Font("SansSerif", Font.BOLD, size));
        drawCentered(g, String.valueOf(value), x, y, TILE, TILE);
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
