import java.io.BufferedInputStream;
import java.io.IOException;

public class Main {

    // Fast scanner for clean token parsing
    static class FastScanner {
        private final BufferedInputStream in = new BufferedInputStream(System.in);
        private final byte[] buffer = new byte[1 << 12];
        private int ptr = 0, len = 0;

        private int readByte() throws IOException {
            if (ptr >= len) {
                len = in.read(buffer);
                ptr = 0;
                if (len <= 0) return -1;
            }
            return buffer[ptr++];
        }

        int nextInt() throws IOException {
            int c;
            while ((c = readByte()) != -1 && c <= ' ') ;
            if (c == -1) return Integer.MIN_VALUE;
            int sign = 1;
            if (c == '-') {
                sign = -1;
                c = readByte();
            }
            int res = 0;
            while (c > ' ') {
                res = res * 10 + (c - '0');
                c = readByte();
            }
            return res * sign;
        }

        char nextChar() throws IOException {
            int c;
            while ((c = readByte()) != -1 && c <= ' ') ;
            return (c == -1) ? 0 : (char) c;
        }
    }

    static int N, M, T;
    static char[][] grid;
    static boolean[][][] blocked; // blocked[t][r][c] is true if cell (r, c) has >= 2 active zones at time t
    static boolean[][] visited;
    static boolean[] canReachEnd; // Forward reachability pruning: can reach at least one safe cell at time T
    static int validPathsCount = 0;
    static char[] currentPath;
    static String uniqueAnswer = null;

    static final int[] DR = {-1, 1, 0, 0};
    static final int[] DC = {0, 0, -1, 1};

    public static void main(String[] args) throws IOException {
        FastScanner fs = new FastScanner();

        N = fs.nextInt();
        if (N == Integer.MIN_VALUE) return;
        M = fs.nextInt();

        grid = new char[N][M];
        for (int r = 0; r < N; r++) {
            for (int c = 0; c < M; c++) {
                grid[r][c] = fs.nextChar();
            }
        }

        T = fs.nextInt();
        int K = fs.nextInt();

        // If T > N * M, no simple path of T distinct cells can exist
        if (T > N * M) {
            System.out.println("Impossible");
            return;
        }

        // activeCount[t][r][c] stores how many cooling zones cover (r, c) at time step t (1-indexed)
        int[][][] activeCount = new int[T + 1][N][M];

        for (int k = 0; k < K; k++) {
            int t = fs.nextInt();
            int r1 = fs.nextInt() - 1;
            int c1 = fs.nextInt() - 1;
            int r2 = fs.nextInt() - 1;
            int c2 = fs.nextInt() - 1;

            int size = (r2 - r1 + 1) * (c2 - c1 + 1);
            // Zones with <= 4 cells are active at t; zones with >= 5 cells are active at t and t + 1
            int endTime = (size <= 4) ? t : Math.min(T, t + 1);

            for (int time = t; time <= endTime; time++) {
                if (time >= 1 && time <= T) {
                    for (int r = r1; r <= r2; r++) {
                        for (int c = c1; c <= c2; c++) {
                            activeCount[time][r][c]++;
                        }
                    }
                }
            }
        }

        blocked = new boolean[T + 1][N][M];
        for (int time = 1; time <= T; time++) {
            for (int r = 0; r < N; r++) {
                for (int c = 0; c < M; c++) {
                    blocked[time][r][c] = (activeCount[time][r][c] >= 2);
                }
            }
        }

        // Backward reachability DP from time T down to 1 to prune dead-end states early
        boolean[][][] reachable = new boolean[T + 1][N][M];
        for (int r = 0; r < N; r++) {
            for (int c = 0; c < M; c++) {
                if (!blocked[T][r][c]) {
                    reachable[T][r][c] = true;
                }
            }
        }
        for (int time = T - 1; time >= 1; time--) {
            for (int r = 0; r < N; r++) {
                for (int c = 0; c < M; c++) {
                    if (blocked[time][r][c]) continue;
                    for (int d = 0; d < 4; d++) {
                        int nr = r + DR[d];
                        int nc = c + DC[d];
                        if (nr >= 0 && nr < N && nc >= 0 && nc < M && reachable[time + 1][nr][nc]) {
                            reachable[time][r][c] = true;
                            break;
                        }
                    }
                }
            }
        }

        visited = new boolean[N][M];
        currentPath = new char[T];

        // Try starting at every safe, reachable cell at time step 1
        for (int r = 0; r < N; r++) {
            for (int c = 0; c < M; c++) {
                if (reachable[1][r][c]) {
                    visited[r][c] = true;
                    currentPath[0] = grid[r][c];
                    dfs(1, r, c, reachable);
                    visited[r][c] = false;

                    // Stop immediately if more than 1 valid path is found
                    if (validPathsCount > 1) {
                        System.out.println("Impossible");
                        return;
                    }
                }
            }
        }

        if (validPathsCount == 1) {
            System.out.println(uniqueAnswer);
        } else {
            System.out.println("Impossible");
        }
    }

    // Backtracking DFS to find simple paths from time step 1 to T, stopping as soon as count > 1
    private static void dfs(int step, int r, int c, boolean[][][] reachable) {
        if (validPathsCount > 1) return;

        if (step == T) {
            validPathsCount++;
            if (validPathsCount == 1) {
                uniqueAnswer = new String(currentPath);
            }
            return;
        }

        int nextStep = step + 1;
        for (int d = 0; d < 4; d++) {
            int nr = r + DR[d];
            int nc = c + DC[d];
            if (nr >= 0 && nr < N && nc >= 0 && nc < M && !visited[nr][nc] && reachable[nextStep][nr][nc]) {
                visited[nr][nc] = true;
                currentPath[step] = grid[nr][nc];
                dfs(nextStep, nr, nc, reachable);
                visited[nr][nc] = false;
                if (validPathsCount > 1) return;
            }
        }
    }
}
