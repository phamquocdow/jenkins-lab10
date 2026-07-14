pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Đang lấy mã nguồn...'
            }
        }

        stage('Build') {
            steps {
                echo 'Đang build ứng dụng...'
                powershell 'Write-Host "Build OK"'
            }
        }

        stage('Test') {
            steps {
                echo 'Đang chạy test...'
                powershell 'Write-Host "Test OK"'
            }
        }

        // stage('Simulate Failure') {
        //     steps {
        //         echo 'Đang mô phỏng lỗi để kiểm tra post-actions...'
        //         powershell 'exit 1'
        //     }
        // }
    }

    post {
        always {
            echo 'Quá trình Pipeline đã kết thúc. Đang dọn dẹp workspace...'
            cleanWs()
            // Nếu không có plugin Workspace Cleanup, dùng:
            // powershell 'Remove-Item -Path * -Recurse -Force -ErrorAction SilentlyContinue'
        }

        success {
            echo '✅ Build thành công!'
        }

        failure {
            echo '❌ Build thất bại! Vui lòng kiểm tra lại mã nguồn.'
        }
    }
}