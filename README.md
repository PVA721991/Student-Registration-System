# Student-Registration-System
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract StudentRegistry {
    struct Student {
        string name;
        uint8 age;
        uint256 id;
        bool isRegistered;
    }

    mapping(uint256 => Student) public students;
    uint256 public studentCount;

    function registerStudent(string memory _name, uint8 _age, uint256 _id) public {
        require(!students[_id].isRegistered, "Student already registered");
        students[_id] = Student(_name, _age, _id, true);
        studentCount++;
    }

    function getStudent(uint256 _id) public view returns (string memory, uint8, uint256, bool) {
        Student memory s = students[_id];
        return (s.name, s.age, s.id, s.isRegistered);
    }
}
