public Static void main(String[] args){

int[] a =In.readInts(args[0]);
Stopwatch stopwatch=new Stopwatch();
//function to measure
StdOut.pringln(ThreeSum.count(a));
double time=stopwatch.elapsedTime();

}
