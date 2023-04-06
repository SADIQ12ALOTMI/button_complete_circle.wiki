Welcome to the button_complete_circle wiki!


# Widget Button_Progress_indictor
``` 
CustomPaint(
                              size: const Size(80.0, 80.0),
                              painter: CircularProgressPainter(
                                progress: _progress,
                                color: kPrimaryColor,
                                strokeWidth: 4.0,
                              ),
                            ),

```
# class CircularProgressPainter 
```
class CircularProgressPainter extends CustomPainter {
  final double progress;
  final Color color;
  final double strokeWidth;

  CircularProgressPainter({
    required this.progress,
    required this.color,
    required this.strokeWidth,
  });

  @override
  void paint(Canvas canvas, Size size) {
    final rect = Rect.fromCircle(
      center: Offset(size.width / 2, size.height / 2),
      radius: min(size.width, size.height) / 2,
    );
    final paint = Paint()
      ..style = PaintingStyle.stroke
      ..strokeWidth = strokeWidth
      ..color = color;
    canvas.drawArc(
      rect,
      -pi / 2,
      2 * pi * progress,
      false,
      paint,
    );
  }

  @override
  bool shouldRepaint(CustomPainter oldDelegate) => true;
}> 
```
