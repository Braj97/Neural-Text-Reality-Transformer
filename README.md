# Neural-Text-Reality-Transformer
Haxe
import Sys;
import haxe.Timer;

class SymbolMatrix {
    public var matrix:Array<Array<Int>>;
    public var size:Int;

    public function new(size:Int) {
        this.size = size;
        matrix = [];
        for (i in 0...size) {
            var row = [];
            for (j in 0...size) {
                row.push(0);
            }
            matrix.push(row);
        }
    }

    public function insert(value:String):Void {
        var chars = value.split("");
        for (i in 0...chars.length - 1) {
            var a = chars[i].charCodeAt(0) % size;
            var b = chars[i + 1].charCodeAt(0) % size;
            matrix[a][b]++;
        }
    }

    public function amplify():Void {
        for (i in 0...size) {
            for (j in 0...size) {
                matrix[i][j] = Std.int(Math.pow(matrix[i][j], 1.2)) % 1000;
            }
        }
    }

    public function distort(t:Float):Void {
        for (i in 0...size) {
            for (j in 0...size) {
                var wave = Math.sin((i + j + t) * 0.1);
                matrix[i][j] += Std.int(wave * 5);
            }
        }
    }

    public function generate():String {
        var output = "";
        for (i in 0...size) {
            for (j in 0...size) {
                if (matrix[i][j] > 5) {
                    output += String.fromCharCode((i * j) % 94 + 33);
                }
            }
        }
        return output;
    }
}

class NeuralTextReality {

    static function pulse(matrix:SymbolMatrix):Void {
        var t = 0.0;
        while (true) {
            Sys.command("clear"); // use "cls" for Windows

            matrix.amplify();
            matrix.distort(t);

            var generated = matrix.generate();

            Sys.println("=== SYMBOLIC REALITY LAYER ===");
            Sys.println(generated);

            t += 0.5;
            Sys.sleep(0.3);
        }
    }

    static function main() {
        Sys.println("Enter initial text seed:");
        var input = Sys.stdin().readLine();

        var matrix = new SymbolMatrix(32);
        matrix.insert(input);

        Sys.println("Transforming language into structure...");
        Sys.sleep(1);

        pulse(matrix);
    }
}
# OUTPUT
https://i.supaimg.com/b9a6aadf-581e-4689-ad73-c02533c4d535.png
