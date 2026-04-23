// Vedika Patel - 240390107035

import javafx.application.Application;
import javafx.scene.Scene;
import javafx.scene.layout.HBox;
import javafx.scene.layout.VBox;
import javafx.scene.shape.Rectangle;
import javafx.scene.paint.Color;
import javafx.scene.text.Text;
import javafx.stage.Stage;

public class GradeBarChart extends Application {

    @Override
    public void start(Stage stage) {

        HBox root = new HBox(20);
        root.setStyle("-fx-alignment: bottom-center; -fx-padding: 20;");

        // Scale factor for height
        double scale = 3;

        // ---------------- Projects (20%) ----------------
        VBox projectsBox = new VBox(5);
        Rectangle projects = new Rectangle(50, 20 * scale);
        projects.setFill(Color.RED);
        Text pText = new Text("Projects - 20%");
        projectsBox.getChildren().addAll(projects, pText);

        // ---------------- Quizzes (10%) ----------------
        VBox quizzesBox = new VBox(5);
        Rectangle quizzes = new Rectangle(50, 10 * scale);
        quizzes.setFill(Color.BLUE);
        Text qText = new Text("Quizzes - 10%");
        quizzesBox.getChildren().addAll(quizzes, qText);

        // ---------------- Midterm (30%) ----------------
        VBox midBox = new VBox(5);
        Rectangle mid = new Rectangle(50, 30 * scale);
        mid.setFill(Color.GREEN);
        Text mText = new Text("Midterm - 30%");
        midBox.getChildren().addAll(mid, mText);

        // ---------------- Final (40%) ----------------
        VBox finalBox = new VBox(5);
        Rectangle fin = new Rectangle(50, 40 * scale);
        fin.setFill(Color.ORANGE);
        Text fText = new Text("Final - 40%");
        finalBox.getChildren().addAll(fin, fText);

        // Add all bars to HBox
        root.getChildren().addAll(projectsBox, quizzesBox, midBox, finalBox);

        Scene scene = new Scene(root, 500, 300);

        stage.setTitle("Grade Bar Chart");
        stage.setScene(scene);
        stage.show();
    }

    public static void main(String[] args) {
        launch(args);
    }
}
